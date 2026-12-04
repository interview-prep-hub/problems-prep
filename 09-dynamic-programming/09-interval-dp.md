# Interval DP

> **Level:** Advanced · **Priority:** T2 · **Time:** 300 min · **Read first:** [Dynamic programming from zero](01-dp-from-zero.md), [Palindrome DP](08-palindrome-dp.md) · **Next:** [State machine DP](10-state-machine-dp.md)

Interval DP solves problems on a line of items where the answer for a piece is built from answers for smaller pieces. You learn to define `dp[l][r]`, to choose the split point, and to fill the table in a safe order.

## Quick revision

- An **interval** is a contiguous piece (no gaps) from index `l` to index `r`.
- **State:** `dp[l][r]` is the best answer for that piece alone.
- **Transition:** try every split point or special item `k` inside the piece, and keep the best.
- **Fill by length:** 1, then 2, then 3. Every smaller piece is then ready.
- The usual cost is O(n^3) time and O(n^2) space: about n^2 / 2 intervals, up to n splits each.
- **Think of the last action, not the first.** The last action often leaves two sides that do not affect each other.
- **Merging adjacent piles:** `dp[l][r] = min(dp[l][k] + dp[k+1][r]) + sum(l..r)`.
- **Matrix chain:** `dp[l][r] = min(dp[l][k] + dp[k+1][r] + p[l] * p[k+1] * p[r+1])`.
- **Burst balloons:** `k` is the **last** balloon burst strictly between the walls `l` and `r`.
- **Guaranteed cost** against the worst answer: take the `max` of the two sides, then the `min` over `k`.
- **Matching ends** (printer, palindromes): equal characters can share one action.
- If `dp[l][r]` does not know enough, add a state for what is attached outside (Remove Boxes).

## How to recognize it

Ask these questions. If all four answers are yes, use interval DP.

1. Is the input a line of items (or a polygon, or a range of numbers) where **order matters**?
2. Can a smaller **contiguous** piece be solved as a problem of the same kind?
3. Can you name one choice, such as the last merge or the root, that cuts a piece into smaller independent pieces, or removes its ends?
4. Is n small, so that about n^3 steps are affordable?

| Words in the problem | What they tell you |
|---|---|
| "merge adjacent", "combine two neighboring piles" | `k` is where the last merge joins the left and right blocks |
| "in what order should you...", and each action changes who is next to whom | Think of the last action |
| "burst", "remove an item, then its neighbors become adjacent" | Fix the item removed last, or add a state for attached items |
| "parenthesize", "different ways to group an expression" | `k` is the operator applied last |
| "cut a stick", "cost is the length of the piece you cut" | `k` is the first cut of the piece |
| "triangulate a polygon" | Fix one edge and choose the third corner |
| "build a search tree with the smallest cost" | `k` is the root |
| "guarantee a win", "worst case cost" over a range of numbers | Minimax: your best choice against the worst answer |
| "take from either end of the row" | State `[l, r]` with only two choices and no split loop |
| "split the string and swap the two parts, again and again" | Two intervals of equal length |
| n at most about 500 | O(n^3) may be intended. For n at most about 100, even O(n^4) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A list of `[start, end]` pairs: overlap, merge, schedule | [Merge intervals](../05-core-patterns/09-merge-intervals.md) | The word "interval" means time ranges there. Sorting solves it. |
| You may merge **any** two piles, not only neighbors | [Greedy with a heap (Huffman)](../06-recursion-backtracking-greedy/07-greedy-classics.md) | Order does not matter, so always merging the two smallest is optimal. |
| Cut a line into groups, and only "where the last group starts" matters | [1D DP](02-one-dimensional-dp.md) | One index is enough, because the left end is always 0. |
| Two different strings, matched from left to right | [LCS and edit distance](07-lcs-and-edit-distance.md) | The state is two prefixes, not one inner piece. |
| Choose any subset or any order of n at most 20 items | [Bitmask DP](12-bitmask-dp.md) | The items already used do not form a contiguous piece. |
| An expression with fixed operator priority | [Stacks for expressions](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) | There is only one grouping, so there is nothing to optimize. |
| Many questions "sum or minimum of `[l, r]`" | [Prefix sums](../05-core-patterns/06-prefix-sums.md) or [sparse table](../12-advanced-data-structures/04-sparse-table-and-rmq.md) | These are range queries, with no choice to make. |
| n is 100,000 | Look for a [greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) or a [monotonic stack](../05-core-patterns/12-monotonic-stack.md) idea | n^2 states do not fit. |

## 1. The idea in plain English

Four piles of sand stand in a row. You may join two **neighbor** piles. The cost is the weight of the new pile. Join until one pile is left, and pay as little as possible.

```text
piles = [6, 4, 4, 6]
```

The tempting rule is "always join the cheapest pair". It joins `4 + 4` first (cost 8), then `6 + 8` (cost 14), then `14 + 6` (cost 20). The total is **42**.

A better order is `6 + 4` (10), then `4 + 6` (10), then `10 + 10` (20). The total is **40**. The greedy rule fails.

Now think about the **very last** join. It always joins two piles. The left one was built from a block at the start of the row. The right one was built from the rest. There are only three places for the border:

```text
[6] | [4 4 6]      [6 4] | [4 6]      [6 4 4] | [6]
```

- The last join costs 20 in all three cases, because it contains every pile.
- The two blocks never touch before the last join. So you can solve each block alone, in the cheapest way.
- You do not know the best border, so you try all three.

A block is a smaller copy of the same problem. Here is every block, shortest first. A single pile costs 0.

| Block (indexes) | Piles | Sum | Borders tried: left + right | Best cost = best + sum |
|---|---|---|---|---|
| 0..1 | 6 4 | 10 | 0+0 | 10 |
| 1..2 | 4 4 | 8 | 0+0 | 8 |
| 2..3 | 4 6 | 10 | 0+0 | 10 |
| 0..2 | 6 4 4 | 14 | 0+8=8, 10+0=10 | 8+14 = 22 |
| 1..3 | 4 4 6 | 14 | 0+10=10, 8+0=8 | 8+14 = 22 |
| 0..3 | 6 4 4 6 | 20 | 0+22=22, 10+10=20, 22+0=22 | 20+20 = **40** |

## 2. The template

Answer these five points for every interval DP.

1. **State.** Say it in words: "`dp[l][r]` is the smallest cost to join piles `l` to `r` into one."
2. **Choice.** The last join splits the block after some index `k`, with `l <= k < r`.
3. **Transition.** `dp[l][r] = min over k of (dp[l][k] + dp[k+1][r]) + sum(l..r)`.
4. **Base case.** `dp[l][l] = 0`.
5. **Answer.** `dp[0][n-1]`.

### Filling by length

`dp[l][r]` reads only shorter intervals. If you loop `l` from 0 upward and `r` from 0 upward, `dp[1][3]` is not ready when `dp[0][3]` needs it. So loop over the **length** first. You fill the table diagonal by diagonal.

```text
        r=0  r=1  r=2  r=3
 l=0     1    2    3    4      the number is the length of [l, r]
 l=1          1    2    3      fill all 1s, then all 2s, and so on
 l=2               1    2      cells below the diagonal (l > r) are unused
 l=3                    1
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long mergeCost(const vector<int>& piles) {
    int n = (int)piles.size();
    if (n == 0) return 0;
    vector<long long> prefix(n + 1, 0);  // prefix[i] = sum of the first i piles
    for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + piles[i];

    vector<vector<long long>> dp(n, vector<long long>(n, 0));  // dp[l][l] = 0
    for (int len = 2; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            dp[l][r] = LLONG_MAX;
            for (int k = l; k < r; k++) {  // the left block ends at k
                dp[l][r] = min(dp[l][r], dp[l][k] + dp[k + 1][r]);
            }
            dp[l][r] += prefix[r + 1] - prefix[l];  // cost of the last join
        }
    }
    return dp[0][n - 1];
}

int main() {
    assert(mergeCost({6, 4, 4, 6}) == 40);  // greedy would pay 42
    assert(mergeCost({4, 1, 3}) == 12);     // join 1+3 first: 4 + 8
    assert(mergeCost({7}) == 0);            // nothing to join
    assert(mergeCost({}) == 0);
    cout << "All tests passed\n";
}
```

### Other safe orders

Looping `l` from `n-1` down to 0, and then `r` from `l+1` up, also works. `dp[l][k]` has the same `l` and a smaller `r`. `dp[k+1][r]` has a larger `l`. Both are done.

**Memoization** (recursion that saves each result) needs no order at all, and is often easiest to write. [P11](#p11-remove-boxes-leetcode-546-hard) uses it.

### Three ways to mark an interval

| Style | Meaning of the two ends | Split looks like | Used for |
|---|---|---|---|
| Closed `[l, r]` | Both ends belong to the piece | `dp[l][k]`, `dp[k+1][r]` | Merging, matrix chain, printer |
| Open `(l, r)` | The ends are fixed **walls** outside the piece | `dp[l][k]`, `dp[k][r]` | Balloons, polygon, stick cuts |
| Half-open `[l, r)` | `l` belongs, `r` does not | `dp[l][k]`, `dp[k+1][r]` with `k < r` | Optimal search tree |

## 3. Think of the last action, not the first

Take balloons `[3, 1, 5]`. Bursting one pays its value times the values of its two current neighbors. A missing neighbor counts as 1.

**Idea 1: choose the first balloon.** Burst the `1`. Now `3` and `5` are neighbors. The left side and the right side affect each other, so you cannot solve them alone.

```text
walls   1 [3  1  5] 1
burst the 1 first  ->  1 [3  5] 1      3 and 5 now touch
```

**Idea 2: choose the last balloon.** Say the `1` is burst last. It stays in place until the end. So it is a **wall** between the two sides.

The balloons on its left and on its right never see each other. When both are empty, the last balloon has only the outer walls as neighbors, so you know its pay exactly.

When the first choice mixes the pieces, ask: "what happens last, and what does it separate?"

Sometimes the **first** action separates well, as in cutting a stick. Check which end of the process gives independent pieces.

## 4. The shapes of interval DP

| Shape | What you try inside `dp[l][r]` | Time | Problems here |
|---|---|---|---|
| Split into two blocks | Every border `k` | O(n^3) | Merging, [P1](#p1-matrix-chain-multiplication-classic-medium), [P6](#p6-boolean-parenthesization-classic-hard) |
| Pick a special item | Every `k` as root, guess, cut, corner or last balloon | O(n^3) | P2 to P5, [P7](#p7-burst-balloons-leetcode-312-hard) |
| Match the ends | An earlier `k` that equals item `r` | O(n^3) | [P8](#p8-strange-printer-leetcode-664-hard) |
| Two intervals | A split length in two strings | O(n^4) | [P9](#p9-scramble-string-leetcode-87-hard) |
| Blocks of k | Only borders that leave a valid left block | O(n^3 / k) | [P10](#p10-minimum-cost-to-merge-stones-leetcode-1000-hard) |
| Extra state | Also remember what is attached outside | O(n^4) | [P11](#p11-remove-boxes-leetcode-546-hard) |
| Take from an end | Only item `l` or item `r` | O(n^2) | Practice list |

The last shape has no loop over `k`. In a game where players take a number from either end, `dp[l][r]` is the best lead (own score minus the other score) of the player to move: `max(a[l] - dp[l+1][r], a[r] - dp[l][r-1])`, with `dp[l][l] = a[l]`.

## 5. Solved problems

### P1. Matrix chain multiplication (Classic, Medium)

**Problem:** Multiply a chain of matrices. Matrix `i` has `p[i]` rows and `p[i+1]` columns. Choose the grouping that needs the fewest multiplications of numbers, and print it. There are at most 26 matrices, and each size is at most 10,000.

**Example:** `p = [5, 4, 6, 2, 7]` describes A (5x4), B (4x6), C (6x2) and D (2x7). The best grouping is `((A(BC))D)` with cost `158`.

**Pattern:** Interval DP

**How to recognize it:** You choose a grouping of a fixed sequence. The order of the matrices cannot change. Whatever you multiply last joins a left block and a right block.

**Brute force:** Try every grouping with plain recursion. The same blocks are solved again and again, and the time is O(3^n).

**Key idea:** Multiplying an `x * y` matrix by a `y * z` matrix costs `x * y * z`. If the last multiplication splits `l..r` after `k`, the left result is `p[l] x p[k+1]` and the right result is `p[k+1] x p[r+1]`. So the last step costs `p[l] * p[k+1] * p[r+1]`.

**Dry run:** filling the table by hand, shortest chains first. Each option is "left cost + right cost + last multiplication".

| l..r | Chain | Options | Best |
|---|---|---|---|
| 0..1 | AB | 0+0+5*4*6 = 120 | 120 |
| 1..2 | BC | 0+0+4*6*2 = 48 | 48 |
| 2..3 | CD | 0+0+6*2*7 = 84 | 84 |
| 0..2 | ABC | A(BC): 0+48+5*4*2 = 88. (AB)C: 120+0+5*6*2 = 180 | 88 |
| 1..3 | BCD | B(CD): 0+84+4*6*7 = 252. (BC)D: 48+0+4*2*7 = 104 | 104 |
| 0..3 | ABCD | A(BCD): 0+104+5*4*7 = 244. (AB)(CD): 120+84+5*6*7 = 414. (ABC)D: 88+0+5*2*7 = 158 | **158** |

The finished table, and the `k` that won in each cell:

```text
 cost    r=0   r=1   r=2   r=3           best k   r=1   r=2   r=3
 l=0       0   120    88   158           l=0       0     0     2
 l=1             0    48   104           l=1             1     2
 l=2                   0    84           l=2                   2
 l=3                         0
```

To rebuild the answer, start at `[0, 3]`. Its `k` is 2, so it is `(ABC)D`. Cell `[0, 2]` has `k = 0`, so ABC is `A(BC)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string grouping(const vector<vector<int>>& split, int l, int r) {
    if (l == r) return string(1, char('A' + l));
    int k = split[l][r];
    return "(" + grouping(split, l, k) + grouping(split, k + 1, r) + ")";
}

pair<long long, string> matrixChain(const vector<int>& p) {
    int n = (int)p.size() - 1;  // number of matrices
    if (n <= 0) return {0, ""};
    vector<vector<long long>> dp(n, vector<long long>(n, 0));
    vector<vector<int>> split(n, vector<int>(n, 0));
    for (int len = 2; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            dp[l][r] = LLONG_MAX;
            for (int k = l; k < r; k++) {
                // 1LL: the product of three sizes can pass the int range
                long long cost = dp[l][k] + dp[k + 1][r] + 1LL * p[l] * p[k + 1] * p[r + 1];
                if (cost < dp[l][r]) {
                    dp[l][r] = cost;
                    split[l][r] = k;  // remember the choice, to print the grouping
                }
            }
        }
    }
    return {dp[0][n - 1], grouping(split, 0, n - 1)};
}

int main() {
    auto result = matrixChain({5, 4, 6, 2, 7});
    assert(result.first == 158 && result.second == "((A(BC))D)");
    assert(matrixChain({10, 30, 5, 60}).first == 4500);  // (AB)C: 1500 + 3000
    assert(matrixChain({3, 4}).first == 0);              // one matrix, nothing to do
    assert(matrixChain({2000, 2000, 2000}).first == 8000000000LL);  // needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time, because there are O(n^2) intervals with up to n splits each. O(n^2) space for the two tables. The recursion that prints the grouping is at most n deep.

### P2. Minimum Score Triangulation of Polygon ([LeetCode 1039](https://leetcode.com/problems/minimum-score-triangulation-of-polygon/), Medium)

**Problem:** A convex polygon has a value on each corner, given in order around it. Cut it into triangles using only its corners. A triangle scores the product of its three values. Find the smallest total. There are 3 to 50 corners, with values 1 to 100.

**Example:** `values = [3, 7, 4, 5]` gives `144`, from the triangles `(3, 4, 5)` and `(3, 7, 4)`.

**Pattern:** Interval DP

**How to recognize it:** "Triangulate" with a cost per triangle. A single triangle cuts the polygon into smaller polygons made of **consecutive** corners.

**Brute force:** Try every triangulation. Their number is a [Catalan number](../11-math-geometry-games/04-combinatorics.md), which grows almost as fast as 4^n.

**Key idea:** Let `dp[l][r]` be the best score for the polygon with corners `l, l+1, ..., r`. The side from `l` to `r` belongs to exactly one triangle. Choose its third corner `k`. The parts `l..k` and `k..r` are left over, and they do not overlap. Two corners make no triangle, so `dp[l][l+1] = 0`.

**Dry run:** on `[3, 7, 4, 5]`.

| Interval | k | Left + right + triangle | Best |
|---|---|---|---|
| 0..2 | 1 | 0 + 0 + 3*7*4 = 84 | 84 |
| 1..3 | 2 | 0 + 0 + 7*4*5 = 140 | 140 |
| 0..3 | 1 | 0 + 140 + 3*7*5 = 245 | |
| 0..3 | 2 | 84 + 0 + 3*4*5 = 144 | **144** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minScoreTriangulation(vector<int>& values) {
        int n = (int)values.size();
        vector<vector<int>> dp(n, vector<int>(n, 0));
        for (int gap = 2; gap < n; gap++) {  // gap = r - l, a triangle needs at least 2
            for (int l = 0; l + gap < n; l++) {
                int r = l + gap;
                dp[l][r] = INT_MAX;
                for (int k = l + 1; k < r; k++) {  // third corner of the triangle on side l-r
                    int triangle = values[l] * values[k] * values[r];
                    dp[l][r] = min(dp[l][r], dp[l][k] + dp[k][r] + triangle);
                }
            }
        }
        return dp[0][n - 1];
    }
};

int main() {
    Solution solution;
    vector<int> square = {3, 7, 4, 5}, triangle = {1, 2, 3}, hexagon = {1, 3, 1, 4, 1, 5};
    assert(solution.minScoreTriangulation(square) == 144);
    assert(solution.minScoreTriangulation(triangle) == 6);  // smallest polygon
    assert(solution.minScoreTriangulation(hexagon) == 13);  // every triangle uses two of the 1s
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time for O(n^2) intervals with up to n corners each. O(n^2) space.

**Edge cases:** exactly 3 corners. The total is at most 48 million (48 triangles of at most 100^3), so `int` is enough.

### P3. Guess Number Higher or Lower II ([LeetCode 375](https://leetcode.com/problems/guess-number-higher-or-lower-ii/), Medium)

**Problem:** A secret number is between 1 and `n`, where `n` is at most 200. A wrong guess `x` costs `x`, and you learn if the secret is higher or lower. Find the smallest amount of money that guarantees a win for every secret.

**Example:** `n = 4` gives `4`. Guess 1 then 3, or 3 then 1. The worst secret costs 4.

**Pattern:** Interval DP

**How to recognize it:** The secret always lies in a range `[l, r]`. A guess `k` shrinks it to `[l, k-1]` or `[k+1, r]`. "Guarantee" means you must plan for the worst answer.

**Brute force:** Plain recursion over every guess and both sides takes O(3^n) time.

**Key idea:** This is **minimax**: you take the smallest value over your choices of the largest value the opponent can force. For guess `k`, the cost is `k + max(dp[l][k-1], dp[k+1][r])`. A range with 0 or 1 numbers costs 0.

Guessing the middle can be wrong. For `n = 5`, guessing 3 first can cost 7, but guessing 4 first costs at most 6.

**Dry run:** on `n = 4`.

| Range | Cost of each first guess | Best |
|---|---|---|
| 1..2 | 1: 1+0=1. 2: 2+0=2 | 1 |
| 2..3 | 2: 2. 3: 3 | 2 |
| 3..4 | 3: 3. 4: 4 | 3 |
| 1..3 | 1: 1+2=3. 2: 2+0=2. 3: 3+1=4 | 2 |
| 2..4 | 2: 2+3=5. 3: 3+0=3. 4: 4+2=6 | 3 |
| 1..4 | 1: 1+3=4. 2: 2+max(0,3)=5. 3: 3+max(1,0)=4. 4: 4+2=6 | **4** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int getMoneyAmount(int n) {
        // size n + 2, so that dp[n + 1][n] (an empty range) can be read
        vector<vector<int>> dp(n + 2, vector<int>(n + 2, 0));
        for (int len = 2; len <= n; len++) {
            for (int l = 1; l + len - 1 <= n; l++) {
                int r = l + len - 1;
                dp[l][r] = INT_MAX;
                for (int k = l; k <= r; k++) {
                    int worst = k + max(dp[l][k - 1], dp[k + 1][r]);  // the secret is on the bad side
                    dp[l][r] = min(dp[l][r], worst);                  // you pick the best guess
                }
            }
        }
        return dp[1][n];
    }
};

int main() {
    Solution solution;
    assert(solution.getMoneyAmount(4) == 4);
    assert(solution.getMoneyAmount(1) == 0);  // the only number is free
    assert(solution.getMoneyAmount(2) == 1);  // guess the cheaper one
    assert(solution.getMoneyAmount(10) == 16);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time and O(n^2) space.

### P4. Minimum Cost to Cut a Stick ([LeetCode 1547](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/), Hard)

**Problem:** A stick covers positions 0 to `n`. You must cut it at every position in `cuts` (all different, inside the stick), in any order. A cut costs the length of the piece you are cutting. Find the smallest total.

**Example:** `n = 7`, `cuts = [1, 3, 4, 5]` gives `16`. Cut at 3 (cost 7), then at 1 (cost 3), at 5 (cost 4) and at 4 (cost 2).

**Pattern:** Interval DP

**How to recognize it:** You choose the order of actions, and the price of an action depends on the piece around it. After one cut, the two pieces are independent.

**Brute force:** Try all m! orders of the `m` cuts.

**Key idea:** `n` can be a million, but there are at most 100 cuts. So index the cut points, not the positions. Sort them and add 0 and `n`. Let `dp[i][j]` be the smallest cost to make all cuts strictly between point `i` and point `j`. The **first** cut `k` of this piece costs `pos[j] - pos[i]`, whichever `k` you choose.

```text
n = 7, cuts = [1, 3, 4, 5]
index:   0   1   2   3   4   5
pos:     0   1   3   4   5   7
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minCost(int n, vector<int>& cuts) {
        vector<int> pos = cuts;
        pos.push_back(0);
        pos.push_back(n);
        sort(pos.begin(), pos.end());  // now the cuts inside (i, j) are exactly the indexes between
        int m = (int)pos.size();
        vector<vector<int>> dp(m, vector<int>(m, 0));
        for (int gap = 2; gap < m; gap++) {  // gap 1 means there is nothing to cut
            for (int i = 0; i + gap < m; i++) {
                int j = i + gap;
                int best = INT_MAX;
                for (int k = i + 1; k < j; k++) best = min(best, dp[i][k] + dp[k][j]);
                dp[i][j] = best + pos[j] - pos[i];  // the first cut pays the whole piece
            }
        }
        return dp[0][m - 1];
    }
};

int main() {
    Solution solution;
    vector<int> sample = {1, 3, 4, 5}, unsorted = {5, 6, 1, 4, 2}, one = {1};
    assert(solution.minCost(7, sample) == 16);
    assert(solution.minCost(2, one) == 2);        // a single cut pays the full length
    assert(solution.minCost(9, unsorted) == 22);  // the input is not sorted
    cout << "All tests passed\n";
}
```

**Complexity:** O(m^3) time and O(m^2) space, where `m` is the number of cuts. The length `n` does not matter.

**Follow-up:** "How is this related to merging piles?" Run the cuts backwards. Each cut becomes a join of two neighbor pieces, and its cost is the joined length. So it is the merging problem on the segment lengths `[1, 2, 1, 1, 2]`.

### P5. Optimal binary search tree (Classic, Hard)

**Problem:** You have sorted keys, and key `i` is searched `freq[i]` times. A search costs the depth of the key, where the root has depth 1. Build the binary search tree with the smallest total cost.

**Example:** keys `[10, 12, 20]` with `freq = [34, 8, 50]` give `142`.

```text
      20                 50 searches * depth 1 =  50
     /
   10                    34 searches * depth 2 =  68
     \
      12                  8 searches * depth 3 =  24     total 142
```

**Pattern:** Interval DP

**How to recognize it:** A [binary search tree](../07-trees/06-bst-from-zero.md) keeps keys in order. So every subtree holds a contiguous range of keys. Choosing the root splits the range in two.

**Brute force:** Try every tree shape. Their number is a Catalan number.

**Key idea:** Use half-open ranges: `dp[l][r]` covers keys `l` to `r-1`. Choose root `k`. Both subtrees move one level down, which adds each of their frequencies once more. The root itself pays its own frequency once. Together that adds the sum of the whole range:

`dp[l][r] = min over k (dp[l][k] + dp[k+1][r]) + sum(l..r-1)`

**Dry run:** on `freq = [34, 8, 50]`.

| Keys | Sum | Root options: left + right | Best + sum |
|---|---|---|---|
| 0..1 | 42 | root 0: 0+8. root 1: 34+0 | 8 + 42 = 50 |
| 1..2 | 58 | root 1: 0+50. root 2: 8+0 | 8 + 58 = 66 |
| 0..2 | 92 | root 0: 0+66. root 1: 34+50. root 2: 50+0 | 50 + 92 = **142** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long optimalBst(const vector<int>& freq) {
    int n = (int)freq.size();
    vector<long long> prefix(n + 1, 0);
    for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + freq[i];

    vector<vector<long long>> dp(n + 1, vector<long long>(n + 1, 0));  // dp[l][l] = empty tree
    for (int len = 1; len <= n; len++) {
        for (int l = 0; l + len <= n; l++) {
            int r = l + len;  // r is not included
            dp[l][r] = LLONG_MAX;
            for (int k = l; k < r; k++) dp[l][r] = min(dp[l][r], dp[l][k] + dp[k + 1][r]);
            dp[l][r] += prefix[r] - prefix[l];  // every key in the range pays one level
        }
    }
    return dp[0][n];
}

int main() {
    assert(optimalBst({34, 8, 50}) == 142);
    assert(optimalBst({}) == 0);
    assert(optimalBst({7}) == 7);
    assert(optimalBst({1, 1, 1}) == 5);      // equal counts: the balanced tree wins
    assert(optimalBst({100, 1, 1}) == 105);  // a chain wins: the hot key must be the root
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time and O(n^2) space.

**Follow-up:** "Can it be faster?" Yes, O(n^2) with Knuth optimization: the best root of `[l, r)` lies between those of `[l, r-1)` and `[l+1, r)`. See [DP optimizations](15-dp-optimizations.md).

### P6. Boolean parenthesization (Classic, Hard)

**Problem:** A string alternates values (`T` or `F`) and operators (`&`, `|`, `^` for exclusive or). Count the ways to fully parenthesize it so that the result is true. The counts grow fast, so return the count [modulo](../11-math-geometry-games/03-modular-arithmetic.md) 1,000,000,007. The string is a valid, non-empty expression.

**Example:** `"T|T&F^T"` gives `4`. There are 5 groupings, and 4 of them are true.

**Pattern:** Interval DP

**How to recognize it:** "Count the ways to parenthesize." The operator applied last splits the expression into a left and a right expression.

**Brute force:** Build and evaluate every grouping. Their number is a Catalan number.

**Key idea:** Counting the true ways is not enough. For `F^x` to be true, `x` must be true, but `T^x` needs `x` false. So store two counts per interval: `t[l][r]` and `f[l][r]`. Every left grouping pairs with every right grouping, so you **multiply** the counts. You **add** over the last operators.

| Operator | True ways (`a` is the left side, `b` the right side) |
|---|---|
| `&` | `at * bt` |
| `\|` | `total - af * bf` |
| `^` | `at * bf + af * bt` |

Here `total = (at + af) * (bt + bf)`, and the false ways are `total - true ways`.

**Dry run:** on `T|T&F^T`. Operands are numbered 0 to 3. Each cell is written `(true, false)`.

| Operands | Text | Last operator: result | Sum |
|---|---|---|---|
| 0..1 | `T\|T` | `\|`: (1,0) | (1,0) |
| 1..2 | `T&F` | `&`: (0,1) | (0,1) |
| 2..3 | `F^T` | `^`: (1,0) | (1,0) |
| 0..2 | `T\|T&F` | `\|`: (1,0). `&`: (0,1) | (1,1) |
| 1..3 | `T&F^T` | `&`: (1,0). `^`: (1,0) | (2,0) |
| 0..3 | all | `\|`: (2,0). `&`: (1,0). `^`: (1,1) | **(4,1)** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int countTrueWays(const string& expr) {
    const long long MOD = 1000000007;
    int n = ((int)expr.size() + 1) / 2;  // number of operands
    vector<vector<long long>> t(n, vector<long long>(n, 0)), f = t;
    for (int i = 0; i < n; i++) {
        t[i][i] = expr[2 * i] == 'T';
        f[i][i] = expr[2 * i] == 'F';
    }
    for (int len = 2; len <= n; len++) {
        for (int l = 0; l + len - 1 < n; l++) {
            int r = l + len - 1;
            for (int k = l; k < r; k++) {
                char op = expr[2 * k + 1];  // the operator right after operand k
                long long at = t[l][k], af = f[l][k], bt = t[k + 1][r], bf = f[k + 1][r];
                long long total = (at + af) * (bt + bf) % MOD;
                long long yes = 0;
                if (op == '&') yes = at * bt % MOD;
                else if (op == '|') yes = (total - af * bf % MOD + MOD) % MOD;
                else yes = (at * bf + af * bt) % MOD;
                t[l][r] = (t[l][r] + yes) % MOD;
                f[l][r] = (f[l][r] + total - yes + MOD) % MOD;  // + MOD: never negative
            }
        }
    }
    return (int)t[0][n - 1];
}

int main() {
    assert(countTrueWays("T|T&F^T") == 4);
    assert(countTrueWays("T") == 1);
    assert(countTrueWays("F") == 0);
    assert(countTrueWays("T^F|F") == 2);  // both groupings are true
    assert(countTrueWays("T|F&F") == 1);  // only T|(F&F)
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time and O(n^2) space, where `n` is the number of values.

### P7. Burst Balloons ([LeetCode 312](https://leetcode.com/problems/burst-balloons/), Hard)

**Problem:** Each balloon has a number. Bursting one earns the product of its number and its two current neighbors' numbers, where a missing neighbor counts as 1. Burst all balloons and earn as much as possible.

**Example:** `nums = [3, 1, 5, 8]` gives `167`, by bursting the values 1, 5, 3, 8 in that order: 15 + 120 + 24 + 8.

**Pattern:** Interval DP

**How to recognize it:** Removing an item makes its neighbors adjacent, so the order changes the prices. Choosing the first balloon does not split the problem. Choosing the last one does.

**Brute force:** Try all n! orders.

**Key idea:** Add a wall of value 1 at both ends. Let `dp[l][r]` be the most you can earn by bursting every balloon **strictly between** `l` and `r`, while `l` and `r` stay. If `k` is burst last, its neighbors at that moment are `l` and `r`:

`dp[l][r] = max over k (dp[l][k] + dp[k][r] + v[l] * v[k] * v[r])`

**Dry run:** on `nums = [3, 1, 5]`, so `v = [1, 3, 1, 5, 1]` at indexes 0 to 4.

| (l, r) | k burst last: left + right + its own pay | Best |
|---|---|---|
| (0,2) | 1: 0+0+3 = 3 | 3 |
| (1,3) | 2: 0+0+15 = 15 | 15 |
| (2,4) | 3: 0+0+5 = 5 | 5 |
| (0,3) | 1: 0+15+15 = 30. 2: 3+0+5 = 8 | 30 |
| (1,4) | 2: 0+5+3 = 8. 3: 15+0+15 = 30 | 30 |
| (0,4) | 1: 0+30+3 = 33. 2: 3+5+1 = 9. 3: 30+0+5 = 35 | **35** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxCoins(vector<int>& nums) {
        vector<int> v = {1};  // left wall
        v.insert(v.end(), nums.begin(), nums.end());
        v.push_back(1);  // right wall
        int m = (int)v.size();
        vector<vector<int>> dp(m, vector<int>(m, 0));  // nothing between neighbors: 0
        for (int gap = 2; gap < m; gap++) {
            for (int l = 0; l + gap < m; l++) {
                int r = l + gap;
                for (int k = l + 1; k < r; k++) {  // k is the LAST balloon burst inside (l, r)
                    int coins = dp[l][k] + dp[k][r] + v[l] * v[k] * v[r];
                    dp[l][r] = max(dp[l][r], coins);
                }
            }
        }
        return dp[0][m - 1];
    }
};

int main() {
    Solution solution;
    vector<int> sample = {3, 1, 5, 8}, traced = {3, 1, 5}, single = {7}, zeros = {0, 0};
    assert(solution.maxCoins(sample) == 167);
    assert(solution.maxCoins(traced) == 35);
    assert(solution.maxCoins(single) == 7);  // both neighbors are walls
    assert(solution.maxCoins(zeros) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time and O(n^2) space. With at most 300 balloons of value at most 100, the answer is at most 300 million, so `int` fits.

**Follow-up:** "Why not burst the smallest first?" On `[1, 2, 3]` that earns 2 + 6 + 3 = 11. Bursting in the order 2, 1, 3 earns 6 + 3 + 3 = 12.

### P8. Strange Printer ([LeetCode 664](https://leetcode.com/problems/strange-printer/), Hard)

**Problem:** A printer prints one run of a single letter per turn, over any range, covering what is there. Find the fewest turns to print the string `s`.

**Example:** `s = "aba"` gives `2`: print `aaa`, then print `b` over the middle.

**Pattern:** Interval DP

**How to recognize it:** One action paints a whole range, and later actions cover parts of it. Matching letters far apart can share a turn. Constraint: length at most 100.

**Brute force:** BFS over all printed strings. Their number grows exponentially.

**Key idea:** Let `dp[l][r]` be the fewest turns to print `s[l..r]` on blank paper. Look at the last letter, `s[r]`:

- Give it its own turn: `dp[l][r-1] + 1`.
- Or, for some earlier `k` with `s[k] == s[r]`, let one turn print both: `dp[l][k] + dp[k+1][r-1]`. An empty range costs 0.

Why is the second choice possible? Take the turn that gives position `k` its letter, and stretch it to `r`. Then print the middle on top. The stretch costs nothing.

Why is nothing else needed? Let turn `T` give `r` its final letter in a best plan. If `T` gives no other position of `l..r` its final letter, then the other turns alone print `l..r-1`. That is the first choice. Otherwise let `k` be the nearest earlier position that `T` finishes, so `s[k] == s[r]`. The positions between `k` and `r` are finished by later turns. Those turns cannot cover `k` or `r`, so they stay inside the middle. All other turns, cut down to `l..k`, print `l..k`. That is the second choice.

**Dry run:** on `"aba"`. A single letter costs 1.

| Range | Own turn | Shared turn | Best |
|---|---|---|---|
| 0..1 `ab` | 1 + 1 = 2 | no earlier `b` | 2 |
| 1..2 `ba` | 1 + 1 = 2 | no earlier `a` | 2 |
| 0..2 `aba` | 2 + 1 = 3 | k=0: dp[0][0] + dp[1][1] = 2 | **2** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int strangePrinter(string s) {
        int n = (int)s.size();
        if (n == 0) return 0;
        vector<vector<int>> dp(n, vector<int>(n, 0));  // cells with l > r stay 0: empty range
        for (int l = n - 1; l >= 0; l--) {             // larger l first, then r upward
            dp[l][l] = 1;
            for (int r = l + 1; r < n; r++) {
                dp[l][r] = dp[l][r - 1] + 1;  // s[r] gets its own turn
                for (int k = l; k < r; k++) {
                    if (s[k] == s[r]) dp[l][r] = min(dp[l][r], dp[l][k] + dp[k + 1][r - 1]);
                }
            }
        }
        return dp[0][n - 1];
    }
};

int main() {
    Solution solution;
    assert(solution.strangePrinter("aba") == 2);
    assert(solution.strangePrinter("aaabbb") == 2);
    assert(solution.strangePrinter("a") == 1);
    assert(solution.strangePrinter("abab") == 3);   // aaa, then each b alone
    assert(solution.strangePrinter("abcba") == 3);  // nested layers: a, then b, then c
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time and O(n^2) space.

### P9. Scramble String ([LeetCode 87](https://leetcode.com/problems/scramble-string/), Hard)

**Problem:** To scramble a string, cut it into two non-empty parts, maybe swap them, and scramble each part the same way. A single letter stays. Given `s1` and `s2` of equal length (at most 30), can `s2` be a scramble of `s1`?

**Example:** `s1 = "abc"`, `s2 = "cab"` gives `true`: cut `ab|c`, then swap.

**Pattern:** Interval DP

**How to recognize it:** The process splits a string recursively. Every part is a contiguous piece of `s1` that must match a contiguous piece of `s2` of the same length.

**Brute force:** Plain recursion over every cut, with and without a swap, takes O(5^n) time.

**Key idea:** A state needs a start in `s1`, a start in `s2` and a length. Both pieces have that length, so you do not need four indexes. Cut after `k` letters of the `s1` piece. Then one of two matches must work:

```text
no swap:  s1:  [ k ][ len-k ]        swap:  s1:  [ k ][ len-k ]
          s2:  [ k ][ len-k ]               s2:  [ len-k ][ k ]
```

**Dry run:** the top level of `"abc"` against `"cab"`.

| k | No swap | Swap | Works? |
|---|---|---|---|
| 1 | `a` with `c`: no | `a` with `b` (last letter): no | no |
| 2 | `ab` with `ca`: no | `ab` with `ab`: yes. `c` with `c`: yes | **yes** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isScramble(string s1, string s2) {
        int n = (int)s1.size();
        if (n != (int)s2.size()) return false;
        if (n == 0) return true;
        // ok[len][i][j]: can s2[j, j+len) be a scramble of s1[i, i+len)?
        vector<vector<vector<char>>> ok(n + 1, vector<vector<char>>(n, vector<char>(n, 0)));
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++) ok[1][i][j] = s1[i] == s2[j];

        for (int len = 2; len <= n; len++) {
            for (int i = 0; i + len <= n; i++) {
                for (int j = 0; j + len <= n; j++) {
                    for (int k = 1; k < len && !ok[len][i][j]; k++) {
                        bool straight = ok[k][i][j] && ok[len - k][i + k][j + k];
                        bool swapped = ok[k][i][j + len - k] && ok[len - k][i + k][j];
                        ok[len][i][j] = straight || swapped;
                    }
                }
            }
        }
        return ok[n][0][0];
    }
};

int main() {
    Solution solution;
    assert(solution.isScramble("abc", "cab"));
    assert(solution.isScramble("great", "rgeat"));
    assert(!solution.isScramble("abcde", "caebd"));
    assert(solution.isScramble("a", "a"));
    assert(!solution.isScramble("a", "b"));
    assert(!solution.isScramble("abcd", "cadb"));  // same letters, but no first cut works
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^4) time: O(n^3) states with up to n cuts each. O(n^3) space.

### P10. Minimum Cost to Merge Stones ([LeetCode 1000](https://leetcode.com/problems/minimum-cost-to-merge-stones/), Hard)

**Problem:** `n` piles stand in a row. One move merges **exactly** `k` neighbor piles and costs their total. Find the smallest cost to get one pile, or `-1` if that is impossible.

**Example:** `stones = [3, 5, 1, 2, 6]`, `k = 3` gives `25`: merge `5, 1, 2` (cost 8), then `3, 8, 6` (cost 17).

**Pattern:** Interval DP

**How to recognize it:** "Merge consecutive piles" with a cost equal to their sum. Constraints: `n` at most 30.

**Brute force:** Try every sequence of moves. The number of sequences grows like a factorial.

**Key idea:** Each move removes `k - 1` piles. So one pile is reachable **exactly when** `(n - 1)` is divisible by `k - 1`. It is needed, because the count must drop from `n` to 1 in steps of `k - 1`. It is enough, because while more than one pile is left, there are at least `k` piles, so you can still move.

Now let `dp[l][r]` be the smallest cost to merge the piece `l..r` **as far as possible**. The number of piles left is then fixed: it is between 1 and `k - 1`.

- The first of those final piles comes from a block `l..mid` merged into exactly one pile. So the length of that block is 1, `k`, `2k - 1`, and so on: `mid` moves in steps of `k - 1`.
- The rest, `mid+1..r`, is also merged as far as possible.
- If `(len - 1)` is divisible by `k - 1`, the whole piece becomes one pile. The block and the rest then form exactly `k` piles, and one last merge adds `sum(l..r)`.

**Dry run:** on `[3, 5, 1, 2, 6]` with `k = 3`. Pieces shorter than 3 cost 0, because no move fits.

| Piece | Values of mid: left + right | Becomes one pile? | dp |
|---|---|---|---|
| 0..2 | 0: 0+0 | yes, add 9 | 9 |
| 1..3 | 1: 0+0 | yes, add 8 | 8 |
| 2..4 | 2: 0+0 | yes, add 9 | 9 |
| 0..3 | 0: 0+8. 2: 9+0 | no, 2 piles stay | 8 |
| 1..4 | 1: 0+9. 3: 8+0 | no, 2 piles stay | 8 |
| 0..4 | 0: 0+8. 2: 9+0 | yes, add 17 | **25** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int mergeStones(vector<int>& stones, int k) {  // needs k >= 2 and at least one pile
        int n = (int)stones.size();
        if ((n - 1) % (k - 1) != 0) return -1;
        vector<int> prefix(n + 1, 0);
        for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + stones[i];

        vector<vector<int>> dp(n, vector<int>(n, 0));  // pieces shorter than k cost 0
        for (int len = k; len <= n; len++) {
            for (int l = 0; l + len <= n; l++) {
                int r = l + len - 1;
                dp[l][r] = INT_MAX;
                // l..mid must shrink to exactly one pile, so mid moves in steps of k - 1
                for (int mid = l; mid < r; mid += k - 1) {
                    dp[l][r] = min(dp[l][r], dp[l][mid] + dp[mid + 1][r]);
                }
                if ((len - 1) % (k - 1) == 0) dp[l][r] += prefix[r + 1] - prefix[l];
            }
        }
        return dp[0][n - 1];
    }
};

int main() {
    Solution solution;
    vector<int> five = {3, 5, 1, 2, 6}, four = {3, 2, 4, 1}, one = {5}, greedyTrap = {6, 4, 4, 6};
    assert(solution.mergeStones(five, 3) == 25);
    assert(solution.mergeStones(four, 2) == 20);
    assert(solution.mergeStones(four, 3) == -1);        // 4 piles can only become 2
    assert(solution.mergeStones(one, 2) == 0);          // already one pile
    assert(solution.mergeStones(greedyTrap, 2) == 40);  // cheapest pair first would give 42
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3 / k) time, because `mid` jumps by `k - 1`. O(n^2) space.

### P11. Remove Boxes ([LeetCode 546](https://leetcode.com/problems/remove-boxes/), Hard)

**Problem:** Boxes of different colors stand in a row. In one move you remove a group of `m` neighbor boxes of one color and earn `m * m` points. Remove all boxes and earn as much as possible.

**Example:** `boxes = [1, 2, 1]` gives `5`: remove the `2` (1 point), then the two `1`s together (4 points).

**Pattern:** Interval DP

**How to recognize it:** Removing items makes equal items neighbors, and a bigger group pays much more. So a piece cannot be solved without knowing what may join it later. Constraint: at most 100 boxes.

**Brute force:** Try every order of moves. The number of orders grows like a factorial.

**Key idea:** `dp[l][r]` is not enough. Add `extra`: the number of boxes with the color of box `r` that wait to the right and will leave together with it. `solve(l, r, extra)` has these choices:

1. Remove box `r` now with its extras: `solve(l, r-1, 0) + (extra + 1)^2`.
2. Keep it for an earlier box `i` of the same color. First clear the middle: `solve(i+1, r-1, 0)`. Then box `r` joins `i`: `solve(l, i, extra + 1)`.

These cover every plan: box `r` leaves with no box of `l..r-1`, or with some of them, and `i` is the nearest.

A shortcut: if box `r-1` has the same color as box `r`, move it into `extra` at once. Splitting them is never best. If they left in groups of sizes `x` and `y`, you could move either of the two boxes into the other's group. Both changes are legal, because the two boxes touch. At least one of them scores more, because `(x+1)^2 + (y-1)^2` plus `(x-1)^2 + (y+1)^2` is more than twice `x^2 + y^2`.

**Dry run:** `solve(0, 2, 0)` on `[1, 2, 1]`.

| Choice | Parts | Total |
|---|---|---|
| Remove box 2 now | solve(0,1,0) = 2, plus 1 | 3 |
| Join box 2 to box 0 | middle solve(1,1,0) = 1, plus solve(0,0,1) = 4 | **5** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<int> memo;  // -1 means not computed
    int n = 0;

    int solve(const vector<int>& boxes, int l, int r, int extra) {
        if (l > r) return 0;
        while (l < r && boxes[r - 1] == boxes[r]) {  // equal neighbors always leave together
            r--;
            extra++;
        }
        int& result = memo[(l * n + r) * n + extra];
        if (result != -1) return result;
        result = solve(boxes, l, r - 1, 0) + (extra + 1) * (extra + 1);
        for (int i = l; i < r; i++) {
            if (boxes[i] != boxes[r]) continue;
            int joined = solve(boxes, i + 1, r - 1, 0) + solve(boxes, l, i, extra + 1);
            result = max(result, joined);
        }
        return result;
    }

public:
    int removeBoxes(vector<int>& boxes) {
        n = (int)boxes.size();
        memo.assign(n * n * n, -1);
        return solve(boxes, 0, n - 1, 0);
    }
};

int main() {
    Solution solution;
    vector<int> sample = {1, 3, 2, 2, 2, 3, 4, 3, 1}, small = {1, 2, 1};
    vector<int> one = {1}, alternating = {1, 2, 1, 2, 1};
    assert(solution.removeBoxes(sample) == 23);
    assert(solution.removeBoxes(small) == 5);
    assert(solution.removeBoxes(one) == 1);
    assert(solution.removeBoxes(alternating) == 11);  // both 2s alone, then three 1s: 1 + 1 + 9
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^4) time in the worst case: O(n^3) states with up to n choices each. O(n^3) space for the memo, plus O(n) recursion depth.

## Common pitfalls

1. **Wrong loop order.** `for l = 0..n-1, for r = l..n-1` reads `dp[k+1][r]` before it is computed. Fill by length, or loop `l` downward, or use memoization.
2. **Mixing interval styles.** Pick one. `dp[l][k] + dp[k][r]` belongs to open intervals with walls. Closed intervals need `dp[l][k] + dp[k+1][r]`. If a call has the same size as its parent, the recursion never ends.
3. **A bad starting value for a minimum.** Starting at 0 keeps the answer 0 forever. Start at `INT_MAX`, and never add to a value that is still `INT_MAX`, because the sum overflows.
4. **Fixing the first action when it mixes the sides.** In Burst Balloons the pay is `v[l] * v[k] * v[r]`, with the **walls**. Not `v[k-1] * v[k] * v[k+1]`: those neighbors are already gone.
5. **Mixing up min and max in minimax.** In Guess Number II, take the `max` of the two sides (the secret works against you), then the `min` over your guesses. Adding both sides is also wrong, because only one of them happens.
6. **A state that forgets the outside.** If what happens outside `[l, r]` changes the value of the piece, add one more dimension.

## Practice list

- [ ] [Unique Binary Search Trees](https://leetcode.com/problems/unique-binary-search-trees/) (LeetCode 96, Medium): choose the root; only the size of a range matters.
- [ ] [Different Ways to Add Parentheses](https://leetcode.com/problems/different-ways-to-add-parentheses/) (LeetCode 241, Medium): split at each operator and combine every left result with every right result.
- [ ] [Predict the Winner](https://leetcode.com/problems/predict-the-winner/) (LeetCode 486, Medium): take from an end; store the score lead of the player to move.
- [ ] [Stone Game VII](https://leetcode.com/problems/stone-game-vii/) (LeetCode 1690, Medium): the lead again, with prefix sums for the points.
- [ ] [Minimum Cost Tree From Leaf Values](https://leetcode.com/problems/minimum-cost-tree-from-leaf-values/) (LeetCode 1130, Medium): split the leaves into a left and a right subtree.
- [ ] [Maximum Score from Performing Multiplication Operations](https://leetcode.com/problems/maximum-score-from-performing-multiplication-operations/) (LeetCode 1770, Hard): ends again; the state is how many you took in total and from the left.
- [ ] [The Score of Students Solving Math Expression](https://leetcode.com/problems/the-score-of-students-solving-math-expression/) (LeetCode 2019, Hard): like P6, but keep the set of possible results.
- [ ] [Selling Pieces of Wood](https://leetcode.com/problems/selling-pieces-of-wood/) (LeetCode 2312, Hard): the two-dimensional version, cut a rectangle across or down.

## Interview questions

<details>
<summary><strong>Q1. Why do you loop over the length first?</strong></summary>

`dp[l][r]` depends only on intervals that are shorter than `[l, r]`. If all shorter lengths are finished first, every value I read is ready.

</details>

<details>
<summary><strong>Q2. In Burst Balloons, why choose the last balloon and not the first?</strong></summary>

After the first burst, balloons from both sides become neighbors, so the two sides depend on each other. If I fix the last balloon, it stays as a wall the whole time. The two sides are then independent, and the last balloon's neighbors are the outer walls.

</details>

<details>
<summary><strong>Q3. Where does O(n^3) come from, and can you do better?</strong></summary>

There are about n^2 / 2 intervals, and each tries up to n split points. For the optimal search tree, and for merging two neighbor piles by sum, Knuth optimization brings it to O(n^2). It needs a special property of the costs, so it does not work for every interval DP, for example not for matrix chain in general.

</details>

<details>
<summary><strong>Q4. How would you return the actual order of actions, not only the cost?</strong></summary>

I store the best `k` for every interval in a second table. Then I walk down from the full interval recursively. For a "last action" DP, I print the two sides first and the action `k` after them.

</details>
