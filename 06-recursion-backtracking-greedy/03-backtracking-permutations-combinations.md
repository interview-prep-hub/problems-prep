# Backtracking: Permutations and Combinations

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Recursion from zero](01-recursion-from-zero.md), [Backtracking: subsets](02-backtracking-subsets.md) · **Next:** [Backtracking: constraint search](04-backtracking-constraint-search.md)

This chapter teaches you to list every order and every selection of a small set of items. Interviewers ask these problems often, and a few small changes to one function solve most of them.

## Quick revision

- **Backtracking** builds an answer one choice at a time: choose, explore with recursion, then undo the choice.
- **Permutation:** the order matters. `[1, 2]` and `[2, 1]` are different. n distinct items have n! full orders.
- **Combination:** the order does not matter, and the size or the sum is fixed. There are C(n, k) ways to pick k of n items.
- **Subset:** any selection of any size. n items have 2^n subsets.
- **Permutations:** every level loops from index 0 and skips used items (a `used` array), or swaps each remaining item into the current position.
- **Combinations:** every level loops from a **start index**, so items are picked only from left to right.
- **Each item once:** recurse with `i + 1`. **An item may repeat:** recurse with `i`.
- **Duplicate values, combinations:** sort, then skip when `i > start && a[i] == a[i - 1]`.
- **Duplicate values, permutations:** sort, then skip when `i > 0 && a[i] == a[i - 1] && !used[i - 1]`.
- **Sorted positive values with a target:** `break` as soon as a value is larger than what remains.
- **Pick k from 1..n:** if you still need `need` numbers, the next one is at most `n - need + 1`.
- **Parentheses:** add `(` while `open < n`. Add `)` while `close < open`.
- **k-th permutation:** do not list them. Use `k - 1`, and divide by factorials to find one item at a time.
- Output is huge, so inputs are tiny. All permutations cost O(n * n!) time.

## How to recognize it

Ask these four questions. If all four answers are yes, use backtracking.

1. Do you have to **list** the answers themselves, not only count them or find the best number?
2. Can you build one answer as a **series of choices**, such as one item after another?
3. Is the input **tiny**? Around 10 items for orders, around 20 for selections, or a small target.
4. Can you tell from a half-built answer which choices are **still allowed**?

A question that asks "how many" can also pass, if the input is tiny: you list the answers and count them.

Then find the type. First, does each position pick from its own fixed set, such as the letters of one digit, or `(` and `)`? Then loop over that set. If not, all positions share one pool of items. Take one answer and swap two different items in it. **Is it a new answer?** If yes, you need permutations. If no, you need combinations or subsets.

```mermaid
flowchart TD
  A["You must list all valid answers"] --> B{"Does each position pick from a fixed set, such as one digit's letters or two bracket characters?"}
  B -->|yes| C["Loop over that set at each level. Add counters if a rule blocks some choices"]
  B -->|no| D{"Does the order inside an answer matter?"}
  D -->|"yes"| E["Permutations: used array or swap"]
  D -->|"no"| F{"Is there a required size or sum?"}
  F -->|"yes"| G["Combinations: start index"]
  F -->|"no, any selection"| H["Subsets"]
```

| Words in the problem | What they tell you |
|---|---|
| "all permutations", "all possible orderings", "all arrangements" | Order matters: used array or swap |
| "count the orderings where every two neighbors" pass a test, tiny n | Permutations: test each new pair before you place the item |
| "all combinations of k numbers", "choose k" | Start index, stop at size k |
| "numbers that sum to target", "return all of them" | Start index plus a remaining target |
| "may be chosen an unlimited number of times" | Recurse with `i`, not `i + 1` |
| "each number may be used once", in a combination | Recurse with `i + 1` |
| "may contain duplicates", "unique permutations", "no duplicate combinations" | Sort, then use a skip rule |
| "each digit maps to some letters", "one from each group" | The level number selects the group |
| "all well-formed", "all valid strings of length n" | Fixed choices, with counters that block bad ones |
| "the k-th permutation", "the k-th string in sorted order" | Count whole blocks and skip them |
| Limits such as `n <= 8`, `n <= 9` | Something like n! is expected |

**The word "combination" is not reliable.** "Letter combinations of a phone number" takes one letter from each group, in a fixed order. "All combinations of well-formed parentheses" means strings with rules. Use the questions above and read the example output.

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "How many combinations sum to target", with larger limits | [Unbounded knapsack](../09-dynamic-programming/05-unbounded-knapsack.md) or [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | You need only a count. Dynamic programming (DP: solve each smaller problem once and reuse it) does not visit every answer. |
| "Fewest coins", "largest value" | [DP from zero](../09-dynamic-programming/01-dp-from-zero.md) | You need one best number, not every way. |
| "Number of ways to choose k of n", with large n | [Combinatorics](../11-math-geometry-games/04-combinatorics.md) | There is a formula. |
| "The **next** permutation" | [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md) | One step is O(n) work on the array itself. No search is needed. |
| "Does s2 contain a permutation of s1" | [Fixed sliding window](../05-core-patterns/04-sliding-window-fixed.md) | Compare letter counts. Never generate the permutations. |
| "All subsets", any size | [Backtracking: subsets](02-backtracking-subsets.md) | There is no target size. Every partial path is an answer. |
| Queens, Sudoku, words in a grid | [Constraint search](04-backtracking-constraint-search.md) | The hard part is checking rules and cutting bad branches early. |
| Best order of about 15 to 20 items | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | n! is too slow. Many orders share the same set of used items. |
| Subset sum with about 40 items | [Meet in the middle](08-meet-in-the-middle.md) | 2^40 is too slow, but two halves of 2^20 are fine. |

## 1. The idea in plain English

You have three people: 1, 2 and 3.

- Who comes to a party? Any group is fine, even nobody. This is a **subset**.
- Who are the 2 people in a team? A team of 1 and 2 is the same as a team of 2 and 1. This is a **combination**.
- How do all 3 stand in a queue? `1 2 3` and `2 1 3` are different queues. This is a **permutation**.

```text
items = {1, 2, 3}

subsets (any size, order ignored):   {} {1} {2} {3} {12} {13} {23} {123}    8 = 2^3
combinations of size 2:              {12} {13} {23}                         3 = C(3,2)
permutations (all items, in order):  123 132 213 231 312 321                6 = 3!
```

Here `n!` ("n factorial") is `1 * 2 * ... * n`. `C(n, k)` ("n choose k") is `n! / (k! * (n - k)!)`.

**Backtracking** is a way to list all of these. Think of walking in a maze. At each fork you pick a path. When you finish it, or it is blocked, you walk back to the fork and pick the next one.

```text
build(path):
    if path is a complete answer:
        save a copy of path
        return
    for each choice that is allowed now:
        add the choice to path          (choose)
        build(path)                     (explore)
        remove the choice from path     (unchoose)
```

The **path** is the list of choices made so far. All the paths together form a **decision tree**. Each node is a path, and each branch adds one choice. A node with no children is a **leaf**. A leaf that is not an answer is a **dead end**.

Only a few details change between problem types:

| Type | The loop tries | Extra state | The path is an answer when |
|---|---|---|---|
| Subsets | indexes from `start`, then `i + 1` | none | always (every node) |
| Combinations of size k | indexes from `start`, then `i + 1` | none | it has k items |
| Combinations with reuse | indexes from `start`, then `i` again | remaining target | remaining is 0 |
| Permutations | every unused index | `used` array | it has n items |
| One from each group | the letters of group number `level` | none | every group gave one item |
| Strings with rules | a few fixed characters | counters | it has the full length |

## 2. Permutations: used array or swap

### The used array

Fill the positions from left to right. Any item that is not already in the path may go next. A `used` array remembers which items are taken.

```text
                       []
          /             |             \
        [1]            [2]            [3]
       /    \         /    \         /    \
   [12]     [13]   [21]    [23]   [31]    [32]
     |        |      |       |      |       |
   [123]    [132]  [213]   [231]  [312]   [321]
```

There are 3 choices, then 2, then 1. That gives `3 * 2 * 1 = 6` leaves. The code is in [P2](#p2-permutations-leetcode-46-medium).

### The swap method

The second method needs no `used` array and no separate path. It splits the array into two parts:

```text
[ fixed positions 0 .. pos-1 | items still free: pos .. n-1 ]
```

To fill position `pos`, swap each free item into it, one at a time. Recurse on `pos + 1`. Then swap back, so that the array is as it was.

```text
nums = [1,2,3]
pos 0: put 1 first -> [1 | 2 3]   pos 1 gives 123, 132
       put 2 first -> [2 | 1 3]   pos 1 gives 213, 231
       put 3 first -> [3 | 2 1]   pos 1 gives 321, 312
```

Look at the last line. The free part is `2 1`, not `1 2`, because of the swap. So the swap method does **not** list permutations in sorted order.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void permuteBySwap(vector<int>& nums, int pos, vector<vector<int>>& result) {
    if (pos == (int)nums.size()) {
        result.push_back(nums);  // every position is fixed
        return;
    }
    for (int i = pos; i < (int)nums.size(); i++) {
        swap(nums[pos], nums[i]);  // i == pos means "keep the current item here"
        permuteBySwap(nums, pos + 1, result);
        swap(nums[pos], nums[i]);  // restore, so that the next i starts from the same array
    }
}

int main() {
    vector<int> nums = {1, 2, 3};
    vector<vector<int>> result;
    permuteBySwap(nums, 0, result);
    assert((nums == vector<int>{1, 2, 3}));  // all swaps were undone
    for (const auto& p : result) {
        for (int x : p) cout << x;
        cout << " ";
    }
    cout << "\n";

    vector<int> one = {5};
    result.clear();
    permuteBySwap(one, 0, result);
    assert((result == vector<vector<int>>{{5}}));
}
```

```text output
123 132 213 231 321 312 
```

| | Used array | Swap method |
|---|---|---|
| Extra memory, besides the output | O(n) for path, flags and stack | O(n) for the stack only |
| Changes the input while running | no | yes, then restores it |
| Sorted input gives sorted output | yes | no |
| Duplicate values | one extra line | needs a record of values already tried at this position |

For duplicates, the swap method cannot just compare neighbors, because swaps break the sorted order. Instead, keep a new set in each call. Skip `nums[i]` if its value is in the set, because it was already tried at position `pos`. Otherwise add the value and do the swap.

Use the used array unless the interviewer asks for the other one. It is easier to explain and to extend.

## 3. Combinations: the start index

Pick 2 numbers from 1 to 4. If every level may take any unused number, you get both `[1,2]` and `[2,1]`. To keep only one of them, force the path to grow from left to right. After you pick `x`, the next level may only pick numbers **larger than x**. The lowest number a level may try is its **start index**.

```text
pick 2 of {1,2,3,4}

                        []  (try 1..4)
          /           |          \         \
        [1]          [2]         [3]       [4]  dead end: nothing larger
      /  |  \        /  \          |
   [12] [13] [14]  [23] [24]     [34]
```

Each combination now appears exactly once, written in increasing order.

**Cut dead ends early.** At the root you need 2 numbers. If you pick 4 first, no second number is left. In general, say you still need `need` numbers and you pick `x` now. The numbers from `x` to `n` must be enough: `n - x + 1 >= need`. So `x <= n - need + 1`. Cutting a branch that cannot give an answer is called **pruning**.

## 4. Reusing elements

Take the items `[1, 2]` and a target sum of 3. Three different questions give three different loops.

| Question | Answers | The loop |
|---|---|---|
| Each item at most once | `[1,2]` | from `start`, recurse with `i + 1` |
| Items may repeat, order ignored | `[1,1,1]`, `[1,2]` | from `start`, recurse with `i` |
| Items may repeat, order matters | `[1,1,1]`, `[1,2]`, `[2,1]` | from 0 at every level |

Passing `i` means "I may take this same item again". It still never goes back to earlier items, so `[2,1]` cannot appear.

Reuse needs a reason to stop. With positive values, the remaining target gets smaller on every call. With a 0 among the values, the recursion would never end.

## 5. Duplicates: the sorted-and-used rule

Say the input is `[1, 1, 2]`. Call the two ones `1a` and `1b`. The program sees two different positions. You see the same value. Without a fix, a list of all orders holds both `1a 1b 2` and `1b 1a 2`. A list of pairs holds both `1a 2` and `1b 2`.

**Step 1: sort.** Equal values are now next to each other, so you can find a twin by looking at index `i - 1`.

**Step 2: force one fixed order on equal copies.** Always take them from the left: `1a` before `1b`.

### In a start-index loop (combinations)

All branches of one loop fill the **same position**. Trying the same value twice for one position builds the same answers twice.

```text
sorted [1a, 1b, 2], pick 2

                     []
          /          |          \
       [1a]        [1b]          [2]
       /   \       skipped: this position already tried a 1
   [1a,1b] [1a,2]
```

```cpp snippet
if (i > start && a[i] == a[i - 1]) continue;  // an earlier branch of this loop used this value
```

`i > start` is the important part. At `i == start`, this is the first branch of the loop. So `[1a, 1b]` survives, because `1b` is the first choice one level down.

Why is every combination listed exactly once? A combination with c copies of a value is built from the c **leftmost** copies. The rule never blocks that path. Any other choice of copies starts a value at a later twin in some loop, and the rule skips it.

### In a used-array loop (permutations)

The loop starts at 0, so there is no `start` to compare with. Ask about the twin on the left instead.

```cpp snippet
if (i > 0 && a[i] == a[i - 1] && !used[i - 1]) continue;  // the left twin must go first
```

If `a[i - 1]` has the same value and is **not** in the path, then taking `a[i]` would put the copies in the wrong order. So skip it. With this rule, the copies of a value always enter the path from left to right. Each different sequence can be built that way in exactly one way. So it appears at least once and at most once.

## 6. Building strings with rules: parentheses

A parentheses string is **well formed** when you can match its characters in pairs: each `(` with its own later `)`, with nothing left over. To check it, read from left to right. The count of `)` must never pass the count of `(`, and the two counts must be equal at the end.

You can enforce this **while** you build, with two counters:

- Add `(` only if `open < n`, because there are only n of them.
- Add `)` only if `close < open`, because there must be an unmatched `(` to close.

```text
n = 2
                  ""
                  |
                 "("
          /              \
       "(("              "()"
        |                  |
       "(()"             "()("
        |                  |
       "(())"            "()()"
```

There are no dead ends. From any node you can still finish: add the missing `(`, then close everything. See [P8](#p8-generate-parentheses-leetcode-22-medium).

## 7. The k-th permutation by math

Write all permutations of `1 2 3 4` in sorted order. There are 24. Now find the 9th one without writing the first 8.

The key fact: for each first digit, the other 3 digits can be arranged in `3! = 6` ways. So the sorted list is made of 4 blocks of size 6. Count from 0, so the 9th permutation has index 8.

```text
index  0..5    1???
index  6..11   2???    <- index 8 is here: 8 / 6 = 1, the second block
index 12..17   3???
index 18..23   4???

inside 2??? the offset is 8 % 6 = 2, and the blocks have size 2! = 2
offset 0..1    21??
offset 2..3    23??    <- 2 / 2 = 1, the second block
offset 4..5    24??

inside 23?? the offset is 2 % 2 = 0
offset 0       2314    <- the answer
offset 1       2341
```

At each position, `offset / blockSize` says **which unused digit** to take, counted from the smallest. `offset % blockSize` is the offset inside that block. This is n steps instead of k steps. The code is in [P9](#p9-permutation-sequence-leetcode-60-hard).

## 8. How big is the output?

| n | Subsets, 2^n | Full permutations, n! | Valid strings with n pairs of parentheses |
|---|---|---|---|
| 4 | 16 | 24 | 14 |
| 8 | 256 | 40,320 | 1,430 |
| 10 | 1,024 | 3,628,800 | 16,796 |
| 12 | 4,096 | 479,001,600 | 208,012 |
| 20 | 1,048,576 | about 2.4 * 10^18 | about 6.6 * 10^9 |

The largest C(n, k) for n = 20 is C(20, 10) = 184,756. The last column holds the **Catalan numbers**, `C(2n, n) / (n + 1)`.

So tiny limits are a hint. `n <= 9` allows n!. `n <= 20` allows 2^n, but not n!. See [Constraints tell you the algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md).

## 9. Solved problems

### P1. Letter Combinations of a Phone Number ([LeetCode 17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/), Medium)

**Problem:** On a phone keypad, the digits 2 to 9 each stand for 3 or 4 letters. Given a string of up to 4 such digits, list every letter string they can spell.

**Example:** `digits = "23"` gives `ad, ae, af, bd, be, bf, cd, ce, cf`. The key 2 holds `abc` and the key 3 holds `def`.

**Pattern:** Backtracking: combinations

**How to recognize it:** "Every possible string" asks for a list. Each digit is a separate group, and you take exactly one letter from each. No `used` array and no start index are needed.

**Brute force:** One nested loop for each digit. You cannot write that when the number of digits is known only at run time. Recursion gives you "as many loops as needed".

**Key idea:** The length of the path is also the number of the next digit to handle.

**Dry run:** on `"23"`.

| path | next digit | what happens |
|---|---|---|
| `""` | 2 | try `a`, `b`, `c` |
| `"a"` | 3 | try `d`, `e`, `f`: record `ad`, `ae`, `af` |
| `"b"` | 3 | record `bd`, `be`, `bf` |
| `"c"` | 3 | record `cd`, `ce`, `cf` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> letterCombinations(string digits) {
        vector<string> result;
        if (digits.empty()) return result;  // otherwise we would return one empty string
        string path;
        build(digits, path, result);
        return result;
    }

private:
    void build(const string& digits, string& path, vector<string>& result) {
        static const vector<string> keys = {"",    "",    "abc",  "def", "ghi",
                                            "jkl", "mno", "pqrs", "tuv", "wxyz"};
        if (path.size() == digits.size()) {
            result.push_back(path);
            return;
        }
        for (char letter : keys[digits[path.size()] - '0']) {
            path.push_back(letter);
            build(digits, path, result);
            path.pop_back();
        }
    }
};

int main() {
    Solution solution;
    assert((solution.letterCombinations("23") ==
            vector<string>{"ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"}));
    assert(solution.letterCombinations("").empty());
    assert((solution.letterCombinations("7") == vector<string>{"p", "q", "r", "s"}));
    vector<string> big = solution.letterCombinations("79");  // two keys with 4 letters
    assert(big.size() == 16 && big.front() == "pw" && big.back() == "sz");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 4^n) time for n digits, because there are at most 4^n strings and each has length n. O(n) extra space for the path and the recursion stack, besides the output.

**Edge cases:** empty input must give an empty list. The current LeetCode limits require at least one digit, but interviewers still ask. The keys 7 and 9 have 4 letters.

### P2. Permutations ([LeetCode 46](https://leetcode.com/problems/permutations/), Medium)

**Problem:** Given up to 6 different integers, return all their orderings.

**Example:** `nums = [1, 2, 3]` gives the 6 orderings `123, 132, 213, 231, 312, 321`.

**Pattern:** Backtracking: permutations

**How to recognize it:** "All permutations". Swapping two items gives a different answer, and every item is used exactly once.

**Brute force:** Build all n^n strings of n positions, then throw away those that repeat an item. For n = 6 that is 46,656 strings to find 720.

**Key idea:** Never create a repeat. A `used` array blocks items that are already in the path.

**Dry run:** on `[1, 2, 3]`, the first branch and the start of the next. `T` means used.

| Step | Action | path | used (for 1, 2, 3) |
|---|---|---|---|
| 1 | take 1 | `[1]` | T F F |
| 2 | take 2 | `[1,2]` | T T F |
| 3 | take 3, record | `[1,2,3]` | T T T |
| 4 | undo 3 | `[1,2]` | T T F |
| 5 | undo 2 | `[1]` | T F F |
| 6 | take 3 | `[1,3]` | T F T |
| 7 | take 2, record | `[1,3,2]` | T T T |
| 8 | undo 2, 3 and 1 | `[]` | F F F |
| 9 | take 2 | `[2]` | F T F |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> permute(vector<int>& nums) {
        vector<vector<int>> result;
        vector<int> path;
        vector<bool> used(nums.size(), false);
        build(nums, used, path, result);
        return result;
    }

private:
    void build(const vector<int>& nums, vector<bool>& used, vector<int>& path,
               vector<vector<int>>& result) {
        if (path.size() == nums.size()) {
            result.push_back(path);  // stores a copy, so later changes do not touch it
            return;
        }
        for (int i = 0; i < (int)nums.size(); i++) {
            if (used[i]) continue;
            used[i] = true;
            path.push_back(nums[i]);
            build(nums, used, path, result);
            path.pop_back();  // undo both changes, in reverse order
            used[i] = false;
        }
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 3};
    assert((solution.permute(a) == vector<vector<int>>{
        {1, 2, 3}, {1, 3, 2}, {2, 1, 3}, {2, 3, 1}, {3, 1, 2}, {3, 2, 1}}));
    vector<int> b = {7};
    assert((solution.permute(b) == vector<vector<int>>{{7}}));
    vector<int> c = {0, -1, 1};  // unsorted, with zero and a negative value
    vector<vector<int>> got = solution.permute(c);
    assert((got.size() == 6 && got[0] == c));
    assert((set<vector<int>>(got.begin(), got.end()).size() == 6));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * n!) time. The tree has fewer than 2 * n! nodes that are not leaves, and each one loops over n items. Copying the n! answers also costs O(n * n!). O(n) extra space for the path, the flags and the stack.

**Edge cases:** one item; negative values and zero. This code needs distinct values. For repeats, see [P7](#p7-permutations-ii-leetcode-47-medium).

**Follow-up:** "Do it without the `used` array." Use the [swap method](#the-swap-method). "Without recursion?" Sort, then call `std::next_permutation` in a loop. It changes the array into the next order in sorted (dictionary) order, and returns false when there is no next one.

### P3. Combinations ([LeetCode 77](https://leetcode.com/problems/combinations/), Medium)

**Problem:** Given `n` (at most 20) and `k` (from 1 to n), list every way to choose k numbers from 1 to n.

**Example:** `n = 4, k = 2` gives `[1,2] [1,3] [1,4] [2,3] [2,4] [3,4]`.

**Pattern:** Backtracking: combinations

**How to recognize it:** "Choose k of n, list all". `[1,2]` and `[2,1]` count as the same answer.

**Brute force:** Try all 2^n subsets and keep those of size k. For n = 20 and k = 2, that is over a million subsets for only 190 answers.

**Key idea:** Pick in increasing order with a start index. Stop the loop at `n - need + 1`, where `need` is how many numbers are still missing.

**Dry run:** on `n = 4, k = 2`.

| path | start | need | values tried | recorded |
|---|---|---|---|---|
| `[]` | 1 | 2 | 1 to 3 | none |
| `[1]` | 2 | 1 | 2 to 4 | `[1,2] [1,3] [1,4]` |
| `[2]` | 3 | 1 | 3 to 4 | `[2,3] [2,4]` |
| `[3]` | 4 | 1 | 4 | `[3,4]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> combine(int n, int k) {
        vector<vector<int>> result;
        vector<int> path;
        build(1, n, k, path, result);
        return result;
    }

private:
    void build(int start, int n, int k, vector<int>& path, vector<vector<int>>& result) {
        if ((int)path.size() == k) {
            result.push_back(path);
            return;
        }
        int need = k - (int)path.size();
        // A larger x would leave fewer than need numbers in x..n.
        for (int x = start; x <= n - need + 1; x++) {
            path.push_back(x);
            build(x + 1, n, k, path, result);  // x + 1, not start + 1
            path.pop_back();
        }
    }
};

int main() {
    Solution solution;
    assert((solution.combine(4, 2) ==
            vector<vector<int>>{{1, 2}, {1, 3}, {1, 4}, {2, 3}, {2, 4}, {3, 4}}));
    assert((solution.combine(1, 1) == vector<vector<int>>{{1}}));
    assert((solution.combine(4, 4) == vector<vector<int>>{{1, 2, 3, 4}}));  // k == n
    assert(solution.combine(5, 1).size() == 5);
    assert(solution.combine(20, 10).size() == 184756);  // C(20, 10)
    cout << "All tests passed\n";
}
```

**Complexity:** O(k * C(n, k)) time. Thanks to pruning, every branch reaches an answer, each answer is at most k steps deep, and copying it costs k. O(k) extra space besides the output.

**Edge cases:** `k = 1`; `k = n`, which has exactly one answer.

**Follow-up:** "Only count them." Do not search. Use the formula, as in [Combinatorics](../11-math-geometry-games/04-combinatorics.md).

### P4. Combination Sum III ([LeetCode 216](https://leetcode.com/problems/combination-sum-iii/), Medium)

**Problem:** Find all sets of exactly `k` different digits from 1 to 9 whose sum is `n`. Here k is from 2 to 9 and n is from 1 to 60.

**Example:** `k = 3, n = 9` gives `[1,2,6] [1,3,5] [2,3,4]`.

**Pattern:** Backtracking: combinations

**How to recognize it:** A fixed size k, a target sum, each digit at most once, and "find all". That is a start index plus a remaining target.

**Brute force:** Check all 2^9 = 512 subsets of the digits. That is fast enough here. The interviewer wants to see you stop bad branches early, which matters when the pool is larger.

**Key idea:** Track `remaining`, the part of the sum still missing. Digits are tried in increasing order. If `x > remaining`, every later digit is too big as well, so `break`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> combinationSum3(int k, int n) {
        vector<vector<int>> result;
        vector<int> path;
        build(1, k, n, path, result);
        return result;
    }

private:
    void build(int start, int k, int remaining, vector<int>& path,
               vector<vector<int>>& result) {
        if ((int)path.size() == k) {
            if (remaining == 0) result.push_back(path);
            return;  // a full path cannot grow, whatever its sum is
        }
        for (int x = start; x <= 9; x++) {
            if (x > remaining) break;  // all later digits are even larger
            path.push_back(x);
            build(x + 1, k, remaining - x, path, result);
            path.pop_back();
        }
    }
};

int main() {
    Solution solution;
    assert((solution.combinationSum3(3, 7) == vector<vector<int>>{{1, 2, 4}}));
    assert((solution.combinationSum3(3, 9) ==
            vector<vector<int>>{{1, 2, 6}, {1, 3, 5}, {2, 3, 4}}));
    assert(solution.combinationSum3(4, 1).empty());   // smallest possible sum is 10
    assert(solution.combinationSum3(2, 18).empty());  // 9 + 9 reuses a digit
    assert((solution.combinationSum3(2, 17) == vector<vector<int>>{{8, 9}}));
    assert((solution.combinationSum3(9, 45) ==
            vector<vector<int>>{{1, 2, 3, 4, 5, 6, 7, 8, 9}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time for these limits, because the search visits each of the 512 subsets of 1 to 9 at most once. O(k) extra space.

**Edge cases:** n smaller than `1 + 2 + ... + k`; n larger than the sum of the k largest digits. Both give an empty list.

### P5. Combination Sum ([LeetCode 39](https://leetcode.com/problems/combination-sum/), Medium)

**Problem:** Given up to 30 different integers (each from 2 to 40) and a `target` up to 40, list all combinations with that sum. You may use each integer any number of times.

**Example:** `candidates = [2,3,6,7], target = 7` gives `[2,2,3]` and `[7]`.

**Pattern:** Backtracking: combinations

**How to recognize it:** "Unlimited number of times" plus "return all combinations". Reuse means that the next call gets `i`, not `i + 1`.

**Brute force:** Try every count of every candidate, from 0 to `target / value`, then check the sum. The number of tries is the product of `(target / value + 1)` over all candidates, so it grows exponentially. Most tries pass the target long before the last candidate.

**Key idea:** Sort. Recurse with `i`, so that the same value may come again. When a candidate is larger than `remaining`, `break`.

**Dry run:** on the example. Each line is one call, shown as the value taken and the sum still missing.

```text
[] 7
|- 2 -> 5
|  |- 2 -> 3
|  |  |- 2 -> 1    dead end
|  |  `- 3 -> 0    record [2,2,3]
|  `- 3 -> 2       dead end (the loop starts at 3, so 2 is not allowed)
|- 3 -> 4
|  `- 3 -> 1       dead end
|- 6 -> 1          dead end
`- 7 -> 0          record [7]
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
        sort(candidates.begin(), candidates.end());  // needed for the break
        vector<vector<int>> result;
        vector<int> path;
        build(candidates, 0, target, path, result);
        return result;
    }

private:
    void build(const vector<int>& a, int start, int remaining, vector<int>& path,
               vector<vector<int>>& result) {
        if (remaining == 0) {
            result.push_back(path);
            return;
        }
        for (int i = start; i < (int)a.size(); i++) {
            if (a[i] > remaining) break;
            path.push_back(a[i]);
            build(a, i, remaining - a[i], path, result);  // i: this value may be used again
            path.pop_back();
        }
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 3, 6, 7};
    assert((solution.combinationSum(a, 7) == vector<vector<int>>{{2, 2, 3}, {7}}));
    vector<int> b = {2};
    assert(solution.combinationSum(b, 1).empty());
    vector<int> c = {5, 3, 2};  // unsorted input
    assert((solution.combinationSum(c, 8) ==
            vector<vector<int>>{{2, 2, 2, 2}, {2, 3, 3}, {3, 5}}));
    cout << "All tests passed\n";
}
```

**Complexity:** Let T be the target, m the smallest candidate and n the number of candidates. A path has at most `d = T / m` items. For n of at least 2, a loose upper bound is O(n^(d+1)) time, plus the copying of the answers. The real tree is much smaller because of the `break`. O(d) extra space.

**Edge cases:** no combination at all; a target equal to one candidate. A candidate of 0 would recurse forever, and the limits rule it out.

**Follow-up:** "Only count the combinations, with a large target." That is [unbounded knapsack](../09-dynamic-programming/05-unbounded-knapsack.md).

### P6. Combination Sum II ([LeetCode 40](https://leetcode.com/problems/combination-sum-ii/), Medium)

**Problem:** Given up to 100 integers from 1 to 50, possibly with repeats, list all different combinations with sum `target` (at most 30). Each array position may be used once.

**Example:** `candidates = [10,1,2,7,6,1,5], target = 8` gives `[1,1,6] [1,2,5] [1,7] [2,6]`.

**Pattern:** Backtracking: combinations

**How to recognize it:** "Used once" means `i + 1`. Repeated values in the input plus "no duplicate combinations" means sort and skip.

**Brute force:** Generate all subsets and put the good ones in a `set` to remove copies. With 100 items there are 2^100 subsets.

**Key idea:** Skip a value if an earlier branch of the **same loop** used it: `i > start && a[i] == a[i - 1]`. See [the rule](#5-duplicates-the-sorted-and-used-rule).

**Dry run:** the sorted array is `[1,1,2,5,6,7,10]`. These are the branches of the first loop (`start = 0`).

| i | value | action | found in this branch |
|---|---|---|---|
| 0 | 1 | take | `[1,1,6] [1,2,5] [1,7]` |
| 1 | 1 | skip: `i > start` and same as before | none |
| 2 | 2 | take | `[2,6]` |
| 3 to 5 | 5, 6, 7 | take | nothing reaches 8 |
| 6 | 10 | break: larger than 8 | none |

Inside branch `i = 0`, the next loop has `start = 1`. There the second `1` is allowed, because `i == start`. That is how `[1,1,6]` is found.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> combinationSum2(vector<int>& candidates, int target) {
        sort(candidates.begin(), candidates.end());
        vector<vector<int>> result;
        vector<int> path;
        build(candidates, 0, target, path, result);
        return result;
    }

private:
    void build(const vector<int>& a, int start, int remaining, vector<int>& path,
               vector<vector<int>>& result) {
        if (remaining == 0) {
            result.push_back(path);
            return;
        }
        for (int i = start; i < (int)a.size(); i++) {
            if (a[i] > remaining) break;
            if (i > start && a[i] == a[i - 1]) continue;  // same value, same position
            path.push_back(a[i]);
            build(a, i + 1, remaining - a[i], path, result);  // each position once
            path.pop_back();
        }
    }
};

int main() {
    Solution solution;
    vector<int> a = {10, 1, 2, 7, 6, 1, 5};
    assert((solution.combinationSum2(a, 8) ==
            vector<vector<int>>{{1, 1, 6}, {1, 2, 5}, {1, 7}, {2, 6}}));
    vector<int> b = {2, 5, 2, 1, 2};
    assert((solution.combinationSum2(b, 5) == vector<vector<int>>{{1, 2, 2}, {5}}));
    vector<int> c = {3};
    assert(solution.combinationSum2(c, 1).empty());
    vector<int> d(100, 1);  // without the skip rule this would try C(100, 30) paths
    assert((solution.combinationSum2(d, 30) == vector<vector<int>>{vector<int>(30, 1)}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time in the worst case: at most 2^n paths, each with a loop or a copy of up to n steps. The small target cuts this down a lot. Sorting adds O(n log n). O(n) extra space.

**Edge cases:** all values equal; no answer; every value larger than the target.

### P7. Permutations II ([LeetCode 47](https://leetcode.com/problems/permutations-ii/), Medium)

**Problem:** Given up to 8 integers that may repeat, list every different ordering once.

**Example:** `nums = [1,1,2]` gives `[1,1,2] [1,2,1] [2,1,1]`. There are 3, not 3! = 6.

**Pattern:** Backtracking: permutations

**How to recognize it:** "Unique permutations" and "may contain duplicates".

**Brute force:** Generate all n! permutations and put them in a `set`. It works for n = 8, but for eight equal values it builds 40,320 copies of one answer.

**Key idea:** Sort. A copy may enter the path only after its equal left twin is already in it.

**Dry run:** on `[1,1,2]`, written as `1a 1b 2`. The table has one row for each call whose path is not complete.

| path | 1a | 1b | 2 |
|---|---|---|---|
| `[]` | take | skip: 1a is not used | take |
| `[1a]` | used | take: 1a is used | take |
| `[1a,1b]` | used | used | take, record `112` |
| `[1a,2]` | used | take, record `121` | used |
| `[2]` | take | skip: 1a is not used | used |
| `[2,1a]` | used | take, record `211` | used |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> permuteUnique(vector<int>& nums) {
        sort(nums.begin(), nums.end());  // puts equal values next to each other
        vector<vector<int>> result;
        vector<int> path;
        vector<bool> used(nums.size(), false);
        build(nums, used, path, result);
        return result;
    }

private:
    void build(const vector<int>& a, vector<bool>& used, vector<int>& path,
               vector<vector<int>>& result) {
        if (path.size() == a.size()) {
            result.push_back(path);
            return;
        }
        for (int i = 0; i < (int)a.size(); i++) {
            if (used[i]) continue;
            if (i > 0 && a[i] == a[i - 1] && !used[i - 1]) continue;  // left twin first
            used[i] = true;
            path.push_back(a[i]);
            build(a, used, path, result);
            path.pop_back();
            used[i] = false;
        }
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 1, 2};
    assert((solution.permuteUnique(a) ==
            vector<vector<int>>{{1, 1, 2}, {1, 2, 1}, {2, 1, 1}}));
    vector<int> b = {2, 2, 2};
    assert((solution.permuteUnique(b) == vector<vector<int>>{{2, 2, 2}}));
    vector<int> c = {3, 0, 3, 0};  // two pairs: 4! / (2! * 2!) = 6
    assert(solution.permuteUnique(c).size() == 6);

    // Compare with next_permutation, which also lists each different order once.
    vector<int> d = {2, -1, 2, -1, 2};
    vector<vector<int>> got = solution.permuteUnique(d), expected;
    sort(d.begin(), d.end());
    do expected.push_back(d);
    while (next_permutation(d.begin(), d.end()));
    assert(got == expected && got.size() == 10);  // 5! / (3! * 2!)
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * n!) time in the worst case, when all values differ. Repeats only remove branches. Sorting adds O(n log n). O(n) extra space.

**Follow-up:** "Avoid the skip rule." Keep a map from value to remaining count. At each level, loop over the **different** values with a count above 0. Two branches can then never pick the same value.

### P8. Generate Parentheses ([LeetCode 22](https://leetcode.com/problems/generate-parentheses/), Medium)

**Problem:** Given `n` from 1 to 8, list every well-formed string made of n pairs of parentheses.

**Example:** `n = 2` gives `(())` and `()()`. A string such as `())(` is not well formed.

**Pattern:** Backtracking: constraint search

**How to recognize it:** "Generate all well-formed strings" with a tiny n. Each position has two choices, and a rule forbids some of them.

**Brute force:** Build all 2^(2n) strings and check each in O(n). For n = 8, only 1,430 of 65,536 strings pass.

**Key idea:** Never write a bad character. Use the two counter rules from [section 6](#6-building-strings-with-rules-parentheses).

**Dry run:** on `n = 2`.

| path | open | close | may add `(` | may add `)` |
|---|---|---|---|---|
| `""` | 0 | 0 | yes | no |
| `(` | 1 | 0 | yes | yes |
| `((` | 2 | 0 | no | yes |
| `(()` | 2 | 1 | no | yes |
| `(())` | 2 | 2 | complete, record | |
| `()` | 1 | 1 | yes | no |
| `()(` | 2 | 1 | no | yes |
| `()()` | 2 | 2 | complete, record | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> generateParenthesis(int n) {
        vector<string> result;
        string path;
        build(n, 0, 0, path, result);
        return result;
    }

private:
    void build(int n, int open, int close, string& path, vector<string>& result) {
        if ((int)path.size() == 2 * n) {
            result.push_back(path);
            return;
        }
        if (open < n) {
            path.push_back('(');
            build(n, open + 1, close, path, result);
            path.pop_back();
        }
        if (close < open) {  // there is an unmatched '(' to close
            path.push_back(')');
            build(n, open, close + 1, path, result);
            path.pop_back();
        }
    }
};

int main() {
    Solution solution;
    assert((solution.generateParenthesis(2) == vector<string>{"(())", "()()"}));
    assert((solution.generateParenthesis(1) == vector<string>{"()"}));
    assert((solution.generateParenthesis(3) ==
            vector<string>{"((()))", "(()())", "(())()", "()(())", "()()()"}));
    assert(solution.generateParenthesis(8).size() == 1430);  // Catalan number C8
    cout << "All tests passed\n";
}
```

**Complexity:** Let C be the n-th Catalan number. There are no dead ends and each answer has 2n characters, so there are at most about 2n * C nodes. Time is O(n * C), including the copies. O(n) extra space.

**Follow-up:** "Add `[]` and `{}`." Counters are no longer enough, because the closing bracket must match the latest opening one. Keep a stack of open brackets while you build.

### P9. Permutation Sequence ([LeetCode 60](https://leetcode.com/problems/permutation-sequence/), Hard)

**Problem:** The permutations of the digits 1 to `n` (n at most 9) are listed in sorted order. Return the `k`-th one as a string, where k counts from 1 and is at most n!.

**Example:** `n = 4, k = 9` gives `"2314"`.

**Pattern:** K-th by counting

**How to recognize it:** You need **one** item at a given position in a sorted list of permutations, not the list. The size of each block is a factorial, so whole blocks can be skipped.

**Brute force:** Start at `123...n` and call `next_permutation` k - 1 times. That is O(n * n!) in the worst case. It passes for n = 9 but is hopeless for n = 20.

**Key idea:** With `m` digits left, each choice of the next digit covers a block of `(m - 1)!` permutations. See [section 7](#7-the-k-th-permutation-by-math).

**Dry run:** on `n = 4, k = 9`, so `index` starts at 8.

| position | unused digits | block | index | index / block | digit taken | new index (index % block) |
|---|---|---|---|---|---|---|
| 1 | 1 2 3 4 | 6 | 8 | 1 | 2 | 2 |
| 2 | 1 3 4 | 2 | 2 | 1 | 3 | 0 |
| 3 | 1 4 | 1 | 0 | 0 | 1 | 0 |
| 4 | 4 | 1 | 0 | 0 | 4 | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string getPermutation(int n, int k) {
        string unused;
        for (int d = 1; d <= n; d++) unused.push_back((char)('0' + d));
        int block = 1;
        for (int f = 2; f < n; f++) block *= f;  // (n - 1)!

        int index = k - 1;  // block arithmetic needs counting from 0
        string result;
        for (int m = n; m >= 1; m--) {
            int pick = index / block;
            result.push_back(unused[pick]);
            unused.erase(unused.begin() + pick);  // keeps the rest in sorted order
            index %= block;
            if (m > 1) block /= m - 1;  // (m - 1)! becomes (m - 2)!
        }
        return result;
    }
};

int main() {
    Solution solution;
    assert(solution.getPermutation(4, 9) == "2314");
    assert(solution.getPermutation(1, 1) == "1");
    assert(solution.getPermutation(3, 3) == "213");
    assert(solution.getPermutation(3, 6) == "321");  // the last one
    assert(solution.getPermutation(9, 362880) == "987654321");

    string p = "12345";  // check every k against the slow method
    for (int k = 1; k <= 120; k++) {
        assert(solution.getPermutation(5, k) == p);
        next_permutation(p.begin(), p.end());
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time: n positions, and each `erase` shifts up to n characters. O(n) space.

**Edge cases:** `k = 1` and `k = n!`. For larger n, `n!` overflows `int` from n = 13 and `long long` from n = 21.

**Follow-up:** "Given a permutation, find its k." Reverse the steps. At each position, count the smaller digits still unused, and multiply by the factorial of the number of positions after it. For `2314`: `1 * 3! + 1 * 2! + 0 + 0 = 8`, so k = 9.

### P10. Number of Squareful Arrays ([LeetCode 996](https://leetcode.com/problems/number-of-squareful-arrays/), Hard)

**Problem:** `nums` holds 1 to 12 integers from 0 to 10^9, possibly with repeats. Count the different orderings in which every two neighbors add up to a **perfect square**: `r * r` for a whole number r, such as 0, 1, 4 or 9. Two orderings are different only if some position holds a different value.

**Example:** `nums = [2,2,7,7]` gives 3: `[2,7,2,7]`, `[7,2,2,7]` and `[7,2,7,2]`. The sums 2 + 2 = 4 and 2 + 7 = 9 are squares. 7 + 7 = 14 is not, so the two 7s must never touch.

**Pattern:** Backtracking: permutations

**How to recognize it:** You count **permutations**, so the order matters. The limit of 12 items is tiny. The rule is about **two neighbors**, so you can test it as soon as you place the second one. Values may repeat, but equal orderings count once. This builds on [P7](#p7-permutations-ii-leetcode-47-medium): the same `used` array and left-twin rule, plus one test before each choice.

**Brute force:** Sort, visit every different order with `next_permutation`, and test all its neighbor pairs. That is O(n * n!) time. Twelve different values have 479,001,600 orders, and each one is built even if its first two items already break the rule.

**Key idea:** A bad pair stays bad, whatever comes after it. So test the new item against the last item **before** you add it. If their sum is not a square, you skip that whole branch. For repeats, the [left-twin rule](#5-duplicates-the-sorted-and-used-rule) builds each different sequence of values in exactly one way. The square test looks only at values. So each valid ordering is counted exactly once.

**Dry run:** on `[2,2,7,7]`, written as `2a 2b 7a 7b`. There is one row for each call whose path is not complete. "Twin" means skipped because the left twin is not used. "14" means skipped because 7 + 7 = 14.

| path | 2a | 2b | 7a | 7b |
|---|---|---|---|---|
| `[]` | take | twin | take | twin |
| `[2a]` | used | take, sum 4 | take, sum 9 | twin |
| `[2a,2b]` | used | used | take, sum 9 | twin |
| `[2a,2b,7a]` | used | used | used | 14 |
| `[2a,7a]` | used | take, sum 9 | used | 14 |
| `[2a,7a,2b]` | used | used | used | take, count `2727` |
| `[7a]` | take, sum 9 | twin | used | 14 |
| `[7a,2a]` | used | take, sum 4 | used | take, sum 9 |
| `[7a,2a,2b]` | used | used | used | take, count `7227` |
| `[7a,2a,7b]` | used | take, count `7272` | used | used |

You only count, so the code does not store the path. The index of its last item is enough.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numSquarefulPerms(vector<int>& nums) {
        sort(nums.begin(), nums.end());  // puts equal values next to each other
        vector<bool> used(nums.size(), false);
        return countOrders(nums, used, 0, -1);
    }

private:
    // placed: items in the path. last: index of its last item, -1 if the path is empty.
    int countOrders(const vector<int>& a, vector<bool>& used, int placed, int last) {
        if (placed == (int)a.size()) return 1;  // every neighbor pair has passed
        int total = 0;
        for (int i = 0; i < (int)a.size(); i++) {
            if (used[i]) continue;
            if (i > 0 && a[i] == a[i - 1] && !used[i - 1]) continue;  // left twin first
            if (last >= 0 && !isSquare((long long)a[last] + a[i])) continue;  // bad pair
            used[i] = true;
            total += countOrders(a, used, placed + 1, i);
            used[i] = false;
        }
        return total;
    }

    bool isSquare(long long x) {
        long long root = llround(sqrt((double)x));  // the only possible whole root
        return root * root == x;
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 2, 7, 7};
    assert(solution.numSquarefulPerms(a) == 3);
    vector<int> b = {1, 17, 8};  // [1,8,17] and [17,8,1]
    assert(solution.numSquarefulPerms(b) == 2);
    vector<int> c = {5};  // no neighbors, so nothing can break the rule
    assert(solution.numSquarefulPerms(c) == 1);
    vector<int> d = {1, 1};  // 1 + 1 = 2
    assert(solution.numSquarefulPerms(d) == 0);
    vector<int> e = {0, 0};  // 0 is a square, and the two copies give one ordering
    assert(solution.numSquarefulPerms(e) == 1);
    vector<int> f = {999983920, 999983921};  // the sum is 44721 * 44721
    assert(solution.numSquarefulPerms(f) == 2);
    vector<int> g(12, 2);  // without the twin rule: 12! full paths
    assert(solution.numSquarefulPerms(g) == 1);
    vector<int> h = {2, 98, 2, 98, 2, 98, 2, 98, 2, 98, 2, 98};
    // 4, 100 and 196 are all squares, so every order passes: C(12, 6) of them.
    assert(solution.numSquarefulPerms(h) == 924);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * n!) time in the worst case: there are fewer than 3 * n! possible paths, and each call loops over n items. The pair test and the twin rule can only remove paths. Sorting adds O(n log n). O(n) extra space for the flags and the recursion stack.

**Edge cases:** one item, where the answer is 1; two zeros, which may touch; all values equal. A sum can reach 2 * 10^9, close to the `int` limit. The answer is at most 12!, so it fits in `int`.

**Follow-up:** "Give a better worst case than n!." The ways to finish a path depend only on which items are used and which item is last. So save the result for each such pair, with the used set stored as the bits of one integer. There are at most n * 2^n pairs and each tries n items: O(n^2 * 2^n) time and O(n * 2^n) space. This is [bitmask DP](../09-dynamic-programming/12-bitmask-dp.md). The twin rule can stay, because it reads only the used set.

## Common pitfalls

1. **Forgetting to undo.** Every `push_back` needs a `pop_back`, and every `used[i] = true` needs `used[i] = false`. Without them, `[1,2,3]` gives only `[1,2,3]`.
2. **Writing `start + 1` instead of `i + 1`** (`x + 1` in [P3](#p3-combinations-leetcode-77-medium)). In P3, taking 3 at the root would then call level two with start 2. It builds wrong answers such as `[3,2]` and `[3,3]`.
3. **Writing `i > 0` in the combination skip rule.** In [P6](#p6-combination-sum-ii-leetcode-40-medium), it also blocks the second `1` one level down, so `[1,1,6]` is lost. Use `i > start`.
4. **Skipping duplicates without sorting.** In `[2,1,2]` the two 2s are not neighbors, so `a[i] == a[i - 1]` never sees them.
5. **Using `break` on unsorted data.** With candidates `[7,2]` and target 2, `7 > 2` ends the loop before 2 is tried. Sort first.
6. **Using a start index for permutations.** The path can then only grow in input order, so only one full permutation appears.
7. **Forgetting `k - 1`** in [P9](#p9-permutation-sequence-leetcode-60-hard). For `n = 3, k = 2`, an index of 2 gives `213`. The right answer is `132`.

## Practice list

- [ ] [Find Unique Binary String](https://leetcode.com/problems/find-unique-binary-string/) (LeetCode 1980, Medium): build strings of length n and stop at the first one that is missing.
- [ ] [Numbers With Same Consecutive Differences](https://leetcode.com/problems/numbers-with-same-consecutive-differences/) (LeetCode 967, Medium): grow a number digit by digit, with no leading zero.
- [ ] [Letter Tile Possibilities](https://leetcode.com/problems/letter-tile-possibilities/) (LeetCode 1079, Medium): permutations of any length with repeated letters.
- [ ] [The k-th Lexicographical String of All Happy Strings of Length n](https://leetcode.com/problems/the-k-th-lexicographical-string-of-all-happy-strings-of-length-n/) (LeetCode 1415, Medium): every block has a power of 2 as its size.
- [ ] [Non-decreasing Subsequences](https://leetcode.com/problems/non-decreasing-subsequences/) (LeetCode 491, Medium): you may not sort, so keep a set of values tried at each level.
- [ ] [Construct the Lexicographically Largest Valid Sequence](https://leetcode.com/problems/construct-the-lexicographically-largest-valid-sequence/) (LeetCode 1718, Medium): try large numbers first and stop at the first full answer.
- [ ] [Minimum Number of Operations to Make String Sorted](https://leetcode.com/problems/minimum-number-of-operations-to-make-string-sorted/) (LeetCode 1830, Hard): find the rank of a permutation with repeated letters, using modular arithmetic.

## Interview questions

<details>
<summary><strong>Q1. How do you decide between a start index and a used array?</strong></summary>

I ask whether swapping two items makes a new answer. If it does not, I use a start index, so the path only grows from left to right and each group appears once. If it does, every level must be able to take any unused item, so I use a used array.

</details>

<details>
<summary><strong>Q2. Why does <code>!used[i - 1]</code> remove duplicate permutations?</strong></summary>

After sorting, equal values are neighbors. The condition skips a copy while its left twin is still free, so copies always enter the path from left to right. Each different sequence has exactly one such assignment of copies. The opposite test, `used[i - 1]`, also gives correct results by forcing right to left, but it walks into many dead ends.

</details>

<details>
<summary><strong>Q3. What is the time complexity of generating all permutations, and can you do better?</strong></summary>

It is O(n * n!), because there are n! answers of length n. You cannot do better when you must write them all out, since the output alone has that size. If the caller needs one at a time, `next_permutation` or an iterator avoids storing them all.

</details>

<details>
<summary><strong>Q4. In Combination Sum, what changes if the order of the numbers matters?</strong></summary>

The loop would start at 0 on every level, so `[2,3]` and `[3,2]` are both listed. If the question only asks how many such sequences exist, I would not use backtracking. I would use DP over the remaining target.

</details>

<details>
<summary><strong>Q5. Why pass the path by reference?</strong></summary>

One shared path is changed and then restored, so each step costs O(1) on average. Passing by value copies the path on every call. A copy is needed only when an answer is saved.

</details>
