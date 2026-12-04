# Counting and Probability DP

> **Level:** Advanced · **Priority:** T2 · **Time:** 240 min · **Read first:** [Grid DP](03-grid-dp.md), [Modular arithmetic](../11-math-geometry-games/03-modular-arithmetic.md) · **Next:** [DP optimizations](15-dp-optimizations.md)

Some problems do not ask for the best choice. They ask **how many** ways there are, **how likely** a result is, or **how long** something takes on average. All three use DP (dynamic programming: solve small states once and reuse their answers), and this chapter teaches how to build those states.

## Quick revision

- **Counting DP:** a state stores the number of ways. Add the ways of cases that cannot happen together. Multiply the ways of independent choices.
- **Exactly once:** every object you count must follow exactly one path through your states. Zero paths means you miss it. Two paths means you count it twice.
- **Modulo:** large counts are returned modulo 1,000,000,007. Take `%` after every addition. Use `long long` before every multiplication. After a subtraction, add the modulus.
- **Layered DP:** when the problem has steps (dice, moves, characters), keep one row for the current step and build the next row.
- **Pull** means a new state collects from old states. **Push** means an old state sends to new states.
- **Range of old states:** if a new state adds up a continuous range of old states, use a running sum (sliding window or prefix sum).
- **Permutations:** build them by inserting one element at a time. The state remembers only what the next insertion needs.
- **Distinct subsequences:** `total = 2 * total - last[c]`, where `last[c]` is the total just before the previous copy of `c`. `total` includes the empty subsequence.
- **Probability DP:** the same recurrence as counting, but each move multiplies by its chance. Use `double`, and no modulus.
- **Stopped processes:** a state that ends the process sends nothing further. Collect its probability once.
- **Expected value:** `E(state) = 1 + sum of p(next) * E(next)`, and `E(end) = 0`. The `1` is the cost of the current step.
- **Self-loop:** if `E(s)` appears on both sides, solve the equation with algebra. Do not call it recursively.
- **Huge input:** if the answer gets very close to a limit (Soup Servings), return the limit above a cut-off.

## How to recognize it

Ask these four questions. If all four answers are yes, use counting or probability DP.

1. Does the question ask for a **number of ways**, a **probability** or an **expected value**?
2. Can you build each outcome as a **sequence of steps**: one die, one move, one character, one element?
3. Is a **small state** enough to decide what can happen next? A state might be the position, the sum so far or the last letter.
4. Do many different histories reach the **same state**? If so, you add them together once and reuse the total.

To find the state, ask: **"To take the next step, what must I know about the past?"** Everything else can be forgotten.

| Words in the problem | What they tell you |
|---|---|
| "number of ways", "how many sequences", "how many strings" | Counting DP |
| "return the answer modulo 10^9 + 7" | The count is huge. Almost always counting DP or combinatorics |
| "n dice", "exactly k steps", "at most k moves" | Layered DP: one layer for each die or move |
| "each letter may only be followed by..." | The state is the last letter |
| "number of permutations with exactly k...", "that match this pattern" | Insert elements one at a time |
| "distinct subsequences", "different strings" | Remove duplicates: last-occurrence subtraction |
| "chosen at random", "return the probability" | Probability DP |
| "answers within 10^-5 are accepted" | The answer is a `double`. For a huge input, a cut-off may be allowed |
| "keeps drawing while the score is below k" | Probability DP with stopping states |
| "expected number of turns", "on average" | Expected value equations |

| Not this pattern if | Use instead | Why |
|---|---|---|
| "return **all** the ways", "list every combination" | [Backtracking: subsets](../06-recursion-backtracking-greedy/02-backtracking-subsets.md) | You must build each answer, so you cannot merge histories into one number. |
| "minimum cost", "maximum score" | [1D DP](02-one-dimensional-dp.md) or [grid DP](03-grid-dp.md) | The states look alike, but you take `min` or `max` instead of adding. |
| Choose or arrange items with no rule between neighbors | [Combinatorics](../11-math-geometry-games/04-combinatorics.md) | A formula such as nCr answers it directly. |
| n is up to 10^9 or more, states are few and every step has the same rule | [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) | You cannot loop n times. |
| "how many numbers from L to R have this digit property" | [Digit DP](13-digit-dp.md) | The steps are the digits, with an upper bound to respect. |
| n is at most about 20 and each item is used once | [Bitmask DP](12-bitmask-dp.md) | The state must remember which items are used. |
| "ways to make an amount" from reusable coins, order does not matter | [Unbounded knapsack](05-unbounded-knapsack.md) | You loop over coins on the outside, so each mix of coins is counted once. |
| "how many times `t` appears in `s` as a subsequence" | [LCS and edit distance](07-lcs-and-edit-distance.md) | You match two strings. It counts position choices, so repeats are **not** removed. |
| Two players who both play their best move | [Game theory](../11-math-geometry-games/08-game-theory.md) | The next move is chosen, not random. |

## 1. The idea in plain English

Think of a small town with one-way streets. You start at corner A and walk until you reach corner E.

```mermaid
graph LR
    A --> B
    A --> C
    B --> D
    C --> D
    C --> E
    D --> E
```

**How many routes go from A to E?** To arrive at a corner, you must come from one of the corners just before it. So you add their numbers.

| Corner | Comes from | Routes |
|---|---|---|
| A | start | 1 |
| B | A | 1 |
| C | A | 1 |
| D | B, C | 1 + 1 = 2 |
| E | C, D | 1 + 2 = 3 |

**If you pick each next street at random, what is the chance that you pass D?** Now each corner **splits** its probability equally between its outgoing streets. A gets 1. B and C get 1/2 each. D gets all of B (1/2) and half of C (1/4), so D = 3/4.

**How many streets do you walk on average?** Work backwards. Let `E(x)` be the average number of streets still to walk from corner x. Each walk costs 1 street, plus the average from where it lands.

```text
E(E) = 0
E(D) = 1 + E(E)                  = 1
E(C) = 1 + 0.5*E(D) + 0.5*E(E)   = 1.5
E(B) = 1 + E(D)                  = 2
E(A) = 1 + 0.5*E(B) + 0.5*E(C)   = 2.75
```

In all three, a corner is a **state** and a street is a **transition** (a step between states). Each state is computed once.

## 2. Counting ways modulo 1,000,000,007

### Two rules

- **Add** when the cases cannot happen together. "The last die shows 1, or it shows 2."
- **Multiply** when you make one choice and then another, and the number of options for the second does not depend on the first. 3 shirts and then 2 hats give 3 * 2 = 6 outfits.

A **recurrence** is a rule that builds the value of a state from other states. Before you trust one, check two things. **Complete:** every object falls into some case. **No overlap:** no object falls into two cases.

Also decide whether **order matters**. For two dice, `1+3` and `3+1` are two different results. For coins in a pocket, they are often the same.

### Why a modulus

Counts grow very fast. 100 yes or no choices give 2^100 results, too big even for `long long`. So the problem asks for the remainder after division by 1,000,000,007. This number is a prime, and the sum of two remainders still fits in `int`. The sum of three may not.

You may take the remainder after every addition, subtraction and multiplication. The final result is the same. **Division is different:** to divide, you need a [modular inverse](../11-math-geometry-games/03-modular-arithmetic.md).

```text
add         (a + b) % MOD
subtract    (a - b + MOD) % MOD          C++ % can give a negative result
multiply    (long long)a * b % MOD       the product needs 64 bits
```

Here `a` and `b` are already from 0 to MOD - 1.

## 3. The layered template

Most problems here move in steps. The states after step `s` form one **layer**. Layer `s + 1` depends only on layer `s`, so you keep two rows.

```text
current = all zeros, except the start state = 1
repeat for each step:
    next = all zeros                      (a fresh row every time)
    for each state with a non-zero value:
        for each allowed move:
            if the move ends the process:
                collect current[state] * weight into the answer, if this end counts
            else:
                next[target] += current[state] * weight
    current = next
answer = what you collected, or the values left in current that count
```

| Kind | Start value | Weight of a move | Number type |
|---|---|---|---|
| Counting | 1 way | 1 | integer, with modulus |
| Probability | probability 1 | chance of that move | `double` |

The loop above **pushes**: old states send values forward. To **pull** is to let `next[target]` add up all old states that reach it. Push is easier when moves can leave the board. Pull is easier when the sources form a range, because then a running sum works.

## 4. Counting permutations with a property

A **permutation** is an ordering of different items. There are n! of them, too many to list for n = 200. Instead, build them **one element at a time**, and keep only what the property needs.

**Way 1: insert the next larger number anywhere.** Take the arrangement `1 2` and insert 3.

```text
1 2 3     no number after the 3:       0 new inverse pairs
1 3 2     one number after the 3:      1 new inverse pair
3 1 2     two numbers after the 3:     2 new inverse pairs
```

(An **inverse pair** is two positions where the earlier number is bigger.) The new number is the largest, so the change depends only on **where** you put it, not on the old arrangement. P9 uses this.

**Way 2: append a new last element by its rank.** The **rank** of an element is how many elements of the current prefix are smaller than it. The prefix `1 0` gets a third element with rank 1:

```text
before:  1 0
new last element takes rank 1, so every old value >= 1 moves up by one
after:   2 0 1
```

The old up and down relations stay the same. So store a prefix of length L as an arrangement of 0 to L-1. Then you only need to remember the rank of the last element to know if the next step goes up or down. P10 uses this.

## 5. Probability states

A probability is a number from 0 to 1. **Add** for cases that cannot happen together. **Multiply** for one random step and then another, where the second chance is measured from the state after the first.

You can compute in two directions.

| Direction | `value[state]` means | Start from | Answer is at |
|---|---|---|---|
| Forward | the chance that the process visits this state | the start state = 1 | the end states |
| Backward | the chance of success if you are in this state now | the end states = 1 or 0 | the start state |

Do not compute a probability as "ways modulo p divided by total ways modulo p". A remainder is not the real count. Work with `double` from the start. Some problems instead ask for the fraction P/Q **modulo** a prime. Then you multiply P by the modular inverse of Q, and everything stays in integers.

## 6. Expected value equations

The **expected value** is the sum of every possible result times its chance. The average of very many tries gets close to it. One fair die has expected value (1+2+3+4+5+6) / 6 = 3.5.

The key tool is **linearity**: the expected value of a sum is the sum of the expected values, even when the parts depend on each other. So average "this step" and "the rest" separately. For the rest, weigh each next state by its chance:

```text
E(state) = cost of this step + sum over next states of  probability * E(next)
E(end)   = 0
```

### Case 1: states only move forward

You move 1 or 2 squares with equal chance. How many turns, on average, until you reach square 3 or beyond? `E(s) = 1 + 0.5*E(s+1) + 0.5*E(s+2)`. Fill from the end.

| s | Calculation | E(s) |
|---|---|---|
| 3 or more | finished | 0 |
| 2 | 1 + 0.5*0 + 0.5*0 | 1 |
| 1 | 1 + 0.5*1 + 0.5*0 | 1.5 |
| 0 | 1 + 0.5*1.5 + 0.5*1 | 2.25 |

### Case 2: a state can return to itself

Each purchase gives one of 3 sticker types, all equally likely. How many purchases until you have all 3? The state is the number of types you own. With 2 types, a purchase is useless with chance 2/3.

```text
E(2) = 1 + (2/3)*E(2) + (1/3)*0
(1/3)*E(2) = 1                       so E(2) = 3
E(1) = 1 + (1/3)*E(1) + (2/3)*3      so E(1) = 4.5
E(0) = 1 + E(1)                      so E(0) = 5.5
```

In general, if you stay with chance p, move `p * E(s)` to the left and divide by `1 - p`.

### Case 3: a failure sends you back to the start

How many coin flips, on average, until you see two heads in a row? The state is the current streak of heads.

```text
E(0) = 1 + 0.5*E(1) + 0.5*E(0)
E(1) = 1 + 0.5*0    + 0.5*E(0)
```

Put the second line into the first: `E(0) = 1.5 + 0.75*E(0)`, so `E(0) = 6`.

For a longer streak, every `E(i)` can be written as `a + b * E(0)`, where a and b are plain numbers. Start at the finished state with a = b = 0 and walk back to state 0. There you get `E(0) = a + b * E(0)`, so `E(0) = a / (1 - b)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Case 1: move 1 or 2 squares. Expected turns from square 0 to reach target or beyond.
double expectedTurns(int target) {
    vector<double> e(target + 2, 0.0);  // finished squares stay 0
    for (int s = target - 1; s >= 0; s--) e[s] = 1 + 0.5 * e[s + 1] + 0.5 * e[s + 2];
    return e[0];
}

// Case 2: expected purchases to own all `types` stickers (types >= 1).
double expectedPurchases(int types) {
    double e = 0.0;  // value when you own every type
    for (int owned = types - 1; owned >= 0; owned--) {
        double stay = (double)owned / types;
        e = (1 + (1 - stay) * e) / (1 - stay);  // self-loop moved to the left side
    }
    return e;
}

// Case 3: expected fair coin flips until `heads` heads in a row (heads from 1 to about 30).
double expectedFlips(int heads) {
    double a = 0.0, b = 0.0;  // E(i) = a + b * E(0), starting at the finished streak
    for (int streak = heads - 1; streak >= 0; streak--) {
        a = 1 + 0.5 * a;    // E(i) = 1 + 0.5 * E(i + 1) + 0.5 * E(0)
        b = 0.5 * b + 0.5;
    }
    return a / (1 - b);
}

int main() {
    assert(fabs(expectedTurns(3) - 2.25) < 1e-9);
    assert(fabs(expectedTurns(0) - 0.0) < 1e-9);  // already finished
    assert(fabs(expectedPurchases(3) - 5.5) < 1e-9);
    assert(fabs(expectedPurchases(1) - 1.0) < 1e-9);
    assert(fabs(expectedFlips(1) - 2.0) < 1e-9);
    assert(fabs(expectedFlips(2) - 6.0) < 1e-9);
    assert(fabs(expectedFlips(3) - 14.0) < 1e-9);  // follows 2^(heads + 1) - 2
    cout << "All tests passed\n";
}
```

**When states form larger cycles** (you can walk left and right on a line), no filling order exists. The equations form a linear system. Solve it with [Gaussian elimination](../11-math-geometry-games/09-gaussian-elimination-and-xor-basis.md), or repeat the updates until the values almost stop changing.

## 7. Solved problems

### P1. Number of Dice Rolls With Target Sum ([LeetCode 1155](https://leetcode.com/problems/number-of-dice-rolls-with-target-sum/), Medium)

**Problem:** You roll `n` dice, each with faces 1 to `k`. Count the rolls whose sum is `target`, modulo 1,000,000,007. (`n, k <= 30`, `target <= 1000`.)

**Example:** `n = 2, k = 3, target = 4` gives `3`: the rolls (1,3), (2,2) and (3,1).

**Pattern:** Counting DP

**How to recognize it:** "Number of ways" with a modulus. The outcome is built die by die. For the next die, only the sum so far matters.

**Brute force:** Try all k^n rolls and add up each one: O(n * k^n) time.

**Key idea:** Let `ways[s]` be the number of ways to get sum `s` with the dice used so far. The new die shows some face `f`, so `next[s]` adds `ways[s - f]` over all faces. The cases do not overlap, because the last die has only one face.

**Dry run:** `n = 2, k = 3, target = 4`.

| Dice used | s=0 | s=1 | s=2 | s=3 | s=4 |
|---|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 | 0 |
| 2 | 0 | 0 | 1 | 2 | 3 |

The last cell is 1 + 1 + 1, one for each face of die 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numRollsToTarget(int n, int k, int target) {
        const int MOD = 1'000'000'007;
        vector<int> ways(target + 1, 0);
        ways[0] = 1;  // zero dice make sum 0 in exactly one way
        for (int die = 0; die < n; die++) {
            vector<int> nextWays(target + 1, 0);  // fresh row: each die is used once
            for (int sum = 1; sum <= target; sum++)
                for (int face = 1; face <= k && face <= sum; face++)
                    nextWays[sum] = (nextWays[sum] + ways[sum - face]) % MOD;
            ways = nextWays;
        }
        return ways[target];
    }
};

int main() {
    Solution solution;
    assert(solution.numRollsToTarget(2, 3, 4) == 3);
    assert(solution.numRollsToTarget(2, 6, 7) == 6);
    assert(solution.numRollsToTarget(3, 6, 2) == 0);    // three dice sum to at least 3
    assert(solution.numRollsToTarget(3, 6, 18) == 1);   // only 6, 6, 6
    assert(solution.numRollsToTarget(30, 30, 500) == 222616187);  // needs the modulus
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * target * k) time, for n rows of `target` sums with `k` faces each. O(target) space for two rows.

**Follow-up:** Can you remove the factor `k`? Yes. Keep a running sum of `ways[s-k]` to `ways[s-1]`. The time becomes O(n * target).

### P2. Out of Boundary Paths ([LeetCode 576](https://leetcode.com/problems/out-of-boundary-paths/), Medium)

**Problem:** A ball starts in a cell of an `m x n` grid. Each move goes up, down, left or right. Count the move sequences of at most `maxMove` moves that take the ball out of the grid, modulo 1,000,000,007. (`m, n, maxMove <= 50`.)

**Example:** `m = 2, n = 2, maxMove = 2`, start `(0,0)` gives `6`: 2 paths leave on move 1, and 4 leave on move 2.

**Pattern:** Counting DP, Grid DP

**How to recognize it:** "Number of paths" with a limit on moves. A cell can be visited many times, so a grid DP by row and column alone has no valid order. Adding the number of moves as a layer gives one.

**Brute force:** Follow all 4 directions recursively: O(4^maxMove).

**Key idea:** Push the number of paths from each cell to its neighbors, one move at a time. When a push leaves the grid, add it to the answer. The path stops there, so it is counted exactly once, and "at most" needs no extra work.

**Dry run:** the example above.

| After move | Ways inside the grid | Left on this move | Answer |
|---|---|---|---|
| 0 | (0,0)=1 | 0 | 0 |
| 1 | (1,0)=1, (0,1)=1 | 2 | 2 |
| 2 | (0,0)=2, (1,1)=2 | 4 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findPaths(int m, int n, int maxMove, int startRow, int startColumn) {
        const int MOD = 1'000'000'007;
        const int dr[4] = {1, -1, 0, 0}, dc[4] = {0, 0, 1, -1};
        vector<vector<int>> cur(m, vector<int>(n, 0));
        cur[startRow][startColumn] = 1;
        int answer = 0;
        for (int step = 0; step < maxMove; step++) {
            vector<vector<int>> nxt(m, vector<int>(n, 0));
            for (int r = 0; r < m; r++)
                for (int c = 0; c < n; c++)
                    for (int d = 0; d < 4; d++) {
                        int nr = r + dr[d], nc = c + dc[d];
                        if (nr < 0 || nr >= m || nc < 0 || nc >= n)
                            answer = (answer + cur[r][c]) % MOD;  // these paths end here
                        else
                            nxt[nr][nc] = (nxt[nr][nc] + cur[r][c]) % MOD;
                    }
            cur = nxt;
        }
        return answer;
    }
};

int main() {
    Solution solution;
    assert(solution.findPaths(2, 2, 2, 0, 0) == 6);
    assert(solution.findPaths(1, 3, 3, 0, 1) == 12);  // 2 + 6 + 4
    assert(solution.findPaths(1, 1, 0, 0, 0) == 0);   // no moves allowed
    assert(solution.findPaths(1, 1, 50, 0, 0) == 4);  // every path leaves on move 1
    cout << "All tests passed\n";
}
```

**Complexity:** O(maxMove * m * n) time, because each move visits every cell once. O(m * n) space.

### P3. Number of Ways to Reach a Position After Exactly k Steps ([LeetCode 2400](https://leetcode.com/problems/number-of-ways-to-reach-a-position-after-exactly-k-steps/), Medium)

**Problem:** Start at `startPos` on an endless number line. Each step goes 1 left or 1 right. Count the step sequences of exactly `k` steps that end at `endPos`, modulo 1,000,000,007.

**Example:** `startPos = 1, endPos = 2, k = 3` gives `3`: RRL, RLR and LRR.

**Pattern:** Counting DP, Combinatorics

**How to recognize it:** "Exactly k steps" and "number of ways". Every step has the same two choices everywhere, with no walls. Then only **how many** steps go right matters, not where you are.

**Brute force:** Try all 2^k sequences: O(k * 2^k).

**Key idea:** Let `d = |endPos - startPos|`. With `r` steps toward the target and `k - r` away, `r - (k - r) = d`, so `r = (k + d) / 2`. It must be a whole number from 0 to k. So you need `d <= k` and `k - d` even. The answer is the number of ways to choose which `r` of the `k` steps go toward the target, written `C(k, r)`. Build it with Pascal's rule: step `k` either goes toward the target or not, so `C(k, r) = C(k-1, r) + C(k-1, r-1)`.

**Dry run:** `d = 1, k = 3, r = 2`.

| Steps | C(steps, 0) | C(steps, 1) | C(steps, 2) |
|---|---|---|---|
| 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 |
| 2 | 1 | 2 | 1 |
| 3 | 1 | 3 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numberOfWays(int startPos, int endPos, int k) {
        const int MOD = 1'000'000'007;
        int distance = abs(endPos - startPos);
        if (distance > k || (k - distance) % 2 != 0) return 0;
        int toward = (k + distance) / 2;
        vector<int> choose(toward + 1, 0);
        choose[0] = 1;
        for (int step = 1; step <= k; step++)
            for (int r = min(step, toward); r >= 1; r--)  // backwards: r - 1 is still the old row
                choose[r] = (choose[r] + choose[r - 1]) % MOD;
        return choose[toward];
    }
};

int main() {
    Solution solution;
    assert(solution.numberOfWays(1, 2, 3) == 3);
    assert(solution.numberOfWays(2, 5, 10) == 0);  // distance 3 and 10 steps: wrong parity
    assert(solution.numberOfWays(7, 7, 2) == 2);   // RL and LR
    assert(solution.numberOfWays(5, 1, 4) == 1);   // all four steps go left
    assert(solution.numberOfWays(3, 3, 10) == 252);  // choose 5 of the 10 steps to go right
    cout << "All tests passed\n";
}
```

**Complexity:** O(k * r) time, which is at most O(k^2). O(r) space, for one row.

**Follow-up:** What if `k` is 10^6? Compute `C(k, r)` from factorials and a modular inverse in O(k) time. See [combinatorics](../11-math-geometry-games/04-combinatorics.md).

### P4. Count Vowels Permutation ([LeetCode 1220](https://leetcode.com/problems/count-vowels-permutation/), Hard)

**Problem:** Count strings of length `n` (at most 20,000) made of vowels, modulo 1,000,000,007. After `a` comes only `e`. After `e` comes `a` or `i`. After `i` comes any vowel except `i`. After `o` comes `i` or `u`. After `u` comes only `a`.

**Example:** `n = 2` gives `10`: ae, ea, ei, ia, ie, io, iu, oi, ou and ua.

**Pattern:** Counting DP, State machine DP

**How to recognize it:** The rules are about **neighbors only**. So the next letter depends on the last letter and nothing else. Five states, `n` layers.

**Brute force:** Generate every valid string: exponential time.

**Key idea:** Keep five counts: valid strings that end in each vowel. Turn the rules around to pull: which letters may come **before** me?

So new `a` = e + i + u, new `e` = a + i, new `i` = e + o, new `o` = i, new `u` = i + o.

**Dry run:**

| Length | a | e | i | o | u | Total |
|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 1 | 5 |
| 2 | 3 | 2 | 2 | 1 | 2 | 10 |
| 3 | 6 | 5 | 3 | 2 | 3 | 19 |
| 4 | 11 | 9 | 7 | 3 | 5 | 35 |
| 5 | 21 | 18 | 12 | 7 | 10 | 68 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countVowelPermutation(int n) {
        const long long MOD = 1'000'000'007;
        long long a = 1, e = 1, i = 1, o = 1, u = 1;  // strings of length 1
        for (int length = 2; length <= n; length++) {
            // Compute all five from the old values before overwriting any of them.
            long long na = (e + i + u) % MOD, ne = (a + i) % MOD, ni = (e + o) % MOD;
            long long no = i, nu = (i + o) % MOD;
            a = na, e = ne, i = ni, o = no, u = nu;
        }
        return (a + e + i + o + u) % MOD;
    }
};

int main() {
    Solution solution;
    assert(solution.countVowelPermutation(1) == 5);
    assert(solution.countVowelPermutation(2) == 10);
    assert(solution.countVowelPermutation(3) == 19);
    assert(solution.countVowelPermutation(5) == 68);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with constant work for each length. O(1) space.

**Follow-up:** What if `n` is 10^18? The new counts are fixed sums of the old ones. So use [matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md): O(5^3 * log n).

### P5. Knight Probability in Chessboard ([LeetCode 688](https://leetcode.com/problems/knight-probability-in-chessboard/), Medium)

**Problem:** A knight on an `n x n` board makes `k` moves. Each time it picks one of its 8 moves with equal chance, and once it leaves the board it stays out. Find the chance that it is still on the board at the end. (`n <= 25`, `k <= 100`.)

**Example:** `n = 3, k = 2`, start `(0,0)` gives `0.0625`.

**Pattern:** Probability DP

**How to recognize it:** Random moves, a fixed number of them, and "return the probability". The future depends only on the current cell.

**Brute force:** Follow all 8^k move sequences: O(8^k).

**Key idea:** Push probability instead of counts. Each cell sends 1/8 of its value to each target on the board. The shares that leave the board are dropped. The answer is the total that remains.

**Dry run:** the example above.

| After move | Probability on the board | Total |
|---|---|---|
| 0 | (0,0)=1 | 1 |
| 1 | (1,2)=1/8, (2,1)=1/8 | 1/4 |
| 2 | (0,0)=2/64, (2,0)=1/64, (0,2)=1/64 | 4/64 = 0.0625 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    double knightProbability(int n, int k, int row, int column) {
        const int dr[8] = {-2, -2, -1, -1, 1, 1, 2, 2};
        const int dc[8] = {-1, 1, -2, 2, -2, 2, -1, 1};
        vector<vector<double>> cur(n, vector<double>(n, 0.0));
        cur[row][column] = 1.0;
        for (int step = 0; step < k; step++) {
            vector<vector<double>> nxt(n, vector<double>(n, 0.0));
            for (int r = 0; r < n; r++)
                for (int c = 0; c < n; c++)
                    for (int d = 0; d < 8; d++) {
                        int nr = r + dr[d], nc = c + dc[d];
                        if (nr >= 0 && nr < n && nc >= 0 && nc < n) nxt[nr][nc] += cur[r][c] / 8.0;
                    }
            cur = nxt;
        }
        double onBoard = 0.0;
        for (const auto& line : cur)
            for (double p : line) onBoard += p;
        return onBoard;
    }
};

int main() {
    Solution solution;
    assert(fabs(solution.knightProbability(3, 2, 0, 0) - 0.0625) < 1e-9);
    assert(fabs(solution.knightProbability(1, 0, 0, 0) - 1.0) < 1e-9);    // no move at all
    assert(fabs(solution.knightProbability(3, 1, 1, 1) - 0.0) < 1e-9);    // the center cannot stay
    assert(fabs(solution.knightProbability(8, 1, 0, 0) - 0.25) < 1e-9);   // 2 of 8 moves
    assert(fabs(solution.knightProbability(25, 3, 12, 12) - 1.0) < 1e-9); // too far from any edge
    cout << "All tests passed\n";
}
```

**Complexity:** O(k * n^2) time: 8 moves per cell per layer. O(n^2) space.

### P6. New 21 Game ([LeetCode 837](https://leetcode.com/problems/new-21-game/), Medium)

**Problem:** You start with 0 points. While you have fewer than `k` points, you draw a random whole number from 1 to `maxPts` and add it. Find the chance that your final score is at most `n`. (`0 <= k <= n <= 10,000`, `1 <= maxPts <= 10,000`.)

**Example:** `n = 3, k = 2, maxPts = 3` gives `8/9`. Only the draws 1 and then 3 end above 3.

**Pattern:** Probability DP, Fixed sliding window

**How to recognize it:** A random process with a **stop rule**. Only the current score matters. Each score is reached from a range of `maxPts` smaller scores.

**Brute force:** Add up the `maxPts` sources one by one for every score: O(n * maxPts).

**Key idea:** Let `reach[x]` be the chance that your score is ever exactly `x`. You come to `x` from a score `j` in `x - maxPts` to `x - 1`, but only if `j < k`, because otherwise you had stopped. So `reach[x]` is the sum of those `reach[j]`, divided by `maxPts`. Keep that sum in a window. Add the scores from `k` to `n` to the answer.

If `k = 0`, or if even the largest final score `k - 1 + maxPts` is at most `n`, the answer is 1.

**Dry run:** the example. The window starts as `reach[0] = 1`.

| x | Window used | reach[x] | Game goes on? | Answer | Window after |
|---|---|---|---|---|---|
| 1 | 1 | 1/3 | yes, add to window | 0 | 4/3 |
| 2 | 4/3 | 4/9 | no | 4/9 | 4/3 |
| 3 | 4/3 | 4/9 | no | 8/9 | 1/3, since reach[0] leaves |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    double new21Game(int n, int k, int maxPts) {
        if (k == 0 || n >= k - 1 + maxPts) return 1.0;
        vector<double> reach(n + 1, 0.0);
        reach[0] = 1.0;
        double window = 1.0, answer = 0.0;  // window: sources of the next score
        for (int x = 1; x <= n; x++) {
            reach[x] = window / maxPts;
            if (x < k) window += reach[x];  // you draw again from x
            else answer += reach[x];        // you stop at x, and x <= n
            int old = x - maxPts;           // too far behind the next score
            if (old >= 0 && old < k) window -= reach[old];
        }
        return answer;
    }
};

int main() {
    Solution solution;
    assert(fabs(solution.new21Game(3, 2, 3) - 8.0 / 9.0) < 1e-9);
    assert(fabs(solution.new21Game(6, 1, 10) - 0.6) < 1e-9);       // one draw only
    assert(fabs(solution.new21Game(0, 0, 1) - 1.0) < 1e-9);        // you never draw
    assert(fabs(solution.new21Game(21, 17, 10) - 0.73278) < 1e-5);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each score enters and leaves the window once. O(n) space.

### P7. Soup Servings ([LeetCode 808](https://leetcode.com/problems/soup-servings/), Medium)

**Problem:** Soups A and B both start with `n` mL. Each turn picks, with equal chance, one way to pour (A, B): (100, 0), (75, 25), (50, 50) or (25, 75). If less is left, pour what is left. The game stops when a soup is empty. Return P(A empties first) + 0.5 * P(both empty on the same turn).

**Example:** `n = 50` gives `0.625`.

**Pattern:** Probability DP

**How to recognize it:** A random process on **two shrinking amounts**, with end states of known value. `n` can be 10^9, which no table can hold. The accepted error of 10^-5 is the hint for a shortcut.

**Key idea:** Count in units of 25 mL, rounding up: `m = ceil(n / 25)`. Solve backward, so `p(a, b)` is the wanted value with `a` and `b` units left. It is the average of the four states after one pour. The end values are 1 (only A empty), 0.5 (both) and 0 (only B). For the cut-off: A loses 2.5 units per turn on average and B only 1.5. So for large `n`, the chance that B empties first or together with A gets extremely small, and the answer approaches 1. Above `n = 4800`, it is within 10^-5 of 1. `p(m, m)` rises with `m`, and the test checks the cut-off.

**Dry run:** `n = 50`, so `m = 2`. An amount of 0 or less means empty.

| Pour in units | Left (A, B) | Value |
|---|---|---|
| (4, 0) | (-2, 2) | 1, A first |
| (3, 1) | (-1, 1) | 1, A first |
| (2, 2) | (0, 0) | 0.5, both |
| (1, 3) | (1, -1) | 0, B first |

The average is 2.5 / 4 = 0.625.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    double soupServings(int n) {
        if (n > 4800) return 1.0;  // closer to 1 than the allowed error
        return solve((n + 24) / 25);
    }
    double solve(int m) {
        vector<vector<double>> p(m + 1, vector<double>(m + 1, 0.0));  // p[a][0] = 0 for a > 0
        p[0][0] = 0.5;
        for (int b = 1; b <= m; b++) p[0][b] = 1.0;
        auto value = [&](int a, int b) { return p[max(a, 0)][max(b, 0)]; };
        for (int a = 1; a <= m; a++)
            for (int b = 1; b <= m; b++)
                p[a][b] = 0.25 * (value(a - 4, b) + value(a - 3, b - 1) +
                                  value(a - 2, b - 2) + value(a - 1, b - 3));
        return p[m][m];
    }
};

int main() {
    Solution solution;
    assert(fabs(solution.soupServings(50) - 0.625) < 1e-9);
    assert(fabs(solution.soupServings(100) - 0.71875) < 1e-9);
    assert(fabs(solution.soupServings(0) - 0.5) < 1e-9);    // both start empty
    assert(fabs(solution.soupServings(1) - 0.625) < 1e-9);  // 1 mL still needs one unit
    assert(solution.soupServings(1000000000) == 1.0);
    assert(solution.solve(4800 / 25) > 1 - 1e-5);           // the cut-off is safe
    cout << "All tests passed\n";
}
```

**Complexity:** O(m^2) time and space. The cut-off keeps `m` at most 192, so both are constant.

### P8. Distinct Subsequences II ([LeetCode 940](https://leetcode.com/problems/distinct-subsequences-ii/), Hard)

**Problem:** A **subsequence** is what remains after you delete zero or more characters and keep the order. Count the different non-empty subsequences of `s` (lowercase letters), modulo 1,000,000,007.

**Example:** `s = "aba"` gives `6`: a, b, ab, aa, ba and aba.

**Pattern:** Counting DP

**How to recognize it:** "**Distinct** subsequences". Take or skip counts 2^n ways of choosing positions, but different choices can spell the same string. You must remove those repeats.

**Brute force:** Put all 2^n subsequences in a hash set: O(n * 2^n) time on average, because each string has up to n characters.

**Key idea:** Let `total` be the number of distinct subsequences so far, with the empty one. A new character `c` can be skipped (the old strings) or appended to each old string. That gives `2 * total`. Some appended strings already existed. They are exactly the ones made at the **previous** `c`, and there are `last[c]` of them, where `last[c]` is the `total` just before that `c`.

Why exactly those? Let the previous `c` be at position p. If `x` is a subsequence of the part before p, then `x + c` already exists. In the other direction, if `x + c` already exists, its `c` sits at position p or earlier, so `x` fits before p.

**Dry run:** `s = "aba"`.

| Char | total before | last[c] | New total | last[c] after |
|---|---|---|---|---|
| a | 1 (empty) | 0 | 2 - 0 = 2 | 1 |
| b | 2 | 0 | 4 - 0 = 4 | 2 |
| a | 4 | 1 | 8 - 1 = 7 | 4 |

Remove the empty string: 6. The 1 string subtracted is `a` itself.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int distinctSubseqII(string s) {
        const long long MOD = 1'000'000'007;
        long long total = 1;  // the empty subsequence
        vector<long long> last(26, 0);
        for (char ch : s) {
            long long before = total;
            total = (2 * total - last[ch - 'a'] + MOD) % MOD;
            last[ch - 'a'] = before;
        }
        return (total - 1 + MOD) % MOD;  // the remainder can be 0, so add MOD
    }
};

int main() {
    Solution solution;
    assert(solution.distinctSubseqII("aba") == 6);
    assert(solution.distinctSubseqII("abc") == 7);  // all different: 2^3 - 1
    assert(solution.distinctSubseqII("aaa") == 3);  // only lengths 1, 2, 3
    assert(solution.distinctSubseqII("abab") == 11);  // lengths 1 to 4: 2 + 4 + 4 + 1
    assert(solution.distinctSubseqII("z") == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with constant work for each character. O(1) space, for 26 saved totals.

**Follow-up:** Another form: let `ends[c]` count the distinct subsequences ending in `c`. On reading `c`, set `ends[c] = 1 + sum of all ends`.

### P9. K Inverse Pairs Array ([LeetCode 629](https://leetcode.com/problems/k-inverse-pairs-array/), Hard)

**Problem:** Count the arrangements of the numbers 1 to `n` that have exactly `k` inverse pairs (an earlier number is bigger than a later one), modulo 1,000,000,007.

**Example:** `n = 3, k = 3` gives `1`: only `3 2 1`.

**Pattern:** Counting DP, Prefix sum

**How to recognize it:** "Count permutations with exactly k of something", with `n` and `k` up to 1,000. Use the insertion method of section 4.

**Brute force:** List all n! arrangements and count pairs in each: O(n! * n^2).

**Key idea:** Insert the number `size` into an arrangement of `size - 1` numbers. It adds from 0 to `size - 1` new pairs. So `next[j] = ways[j] + ways[j-1] + ... + ways[j-size+1]`. That is a window of `size` old values, so keep a running sum. Each arrangement is built once, because removing its largest number gives back one smaller arrangement and one position.

**Dry run:** from size 2, where `ways = [1, 1, 0, 0]` for 0 to 3 pairs, to size 3.

| j | Enters | Leaves (j - 3) | next[j] |
|---|---|---|---|
| 0 | 1 | none | 1 |
| 1 | 1 | none | 2 |
| 2 | 0 | none | 2 |
| 3 | 0 | ways[0] = 1 | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int kInversePairs(int n, int k) {
        const int MOD = 1'000'000'007;
        vector<int> ways(k + 1, 0);
        ways[0] = 1;  // one number, zero pairs
        for (int size = 2; size <= n; size++) {
            vector<int> nxt(k + 1, 0);
            long long window = 0;
            for (int j = 0; j <= k; j++) {
                window += ways[j];
                if (j >= size) window -= ways[j - size];
                window = (window + MOD) % MOD;  // the subtraction can go below zero
                nxt[j] = window;
            }
            ways = nxt;
        }
        return ways[k];
    }
};

int main() {
    Solution solution;
    assert(solution.kInversePairs(3, 3) == 1);
    assert(solution.kInversePairs(3, 0) == 1);
    assert(solution.kInversePairs(3, 1) == 2);  // 1 3 2 and 2 1 3
    assert(solution.kInversePairs(1, 1) == 0);  // one number has no pairs
    assert(solution.kInversePairs(4, 3) == 6);  // counts for 0 to 6 pairs: 1 3 5 6 5 3 1
    assert(solution.kInversePairs(4, 7) == 0);  // the maximum for n = 4 is 6
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * k) time, because each cell updates the window once. O(k) space.

### P10. Valid Permutations for DI Sequence ([LeetCode 903](https://leetcode.com/problems/valid-permutations-for-di-sequence/), Hard)

**Problem:** A string `s` of length `n` holds `D` (down) and `I` (up). Count the arrangements of 0 to `n` where each neighbor pair goes down or up as `s` says, modulo 1,000,000,007.

**Example:** `s = "DID"` gives `5`: 1032, 2031, 2130, 3021 and 3120.

**Pattern:** Counting DP, Prefix sum

**How to recognize it:** "Count permutations" with a rule between **neighbors**, and `n <= 200`. That is too big for [bitmask DP](12-bitmask-dp.md), and the rule needs only the order of the last element.

**Brute force:** Check all (n+1)! arrangements: O((n+1)! * n).

**Key idea:** Append elements by rank (section 4). `ways[j]` counts valid prefixes whose last element has rank `j`. For `I`, the new rank `j` must be above the old last rank, so sum the old ranks `0` to `j - 1`. For `D`, sum the old ranks `j` and above: old rank `j` moves up to `j + 1`, so it is still bigger than the new element. Both sums are running sums.

**Dry run:** `s = "DID"`.

| Read so far | Prefix length | ranks 0, 1, 2, 3 |
|---|---|---|
| nothing | 1 | 1 |
| D | 2 | 1, 0 |
| DI | 3 | 0, 1, 1 |
| DID | 4 | 2, 2, 1, 0 |

The sum is 5. In the example list, two arrangements end in 0, two end in 1 and one ends in 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numPermsDISequence(string s) {
        const int MOD = 1'000'000'007;
        vector<int> ways = {1};  // one element has rank 0
        for (char step : s) {
            int length = ways.size() + 1;
            vector<int> nxt(length, 0);
            int running = 0;
            if (step == 'I') {
                for (int j = 1; j < length; j++) {
                    running = (running + ways[j - 1]) % MOD;  // old ranks below j
                    nxt[j] = running;
                }
            } else {
                for (int j = length - 2; j >= 0; j--) {
                    running = (running + ways[j]) % MOD;      // old ranks j and above
                    nxt[j] = running;
                }
            }
            ways = nxt;
        }
        int total = 0;
        for (int w : ways) total = (total + w) % MOD;
        return total;
    }
};

int main() {
    Solution solution;
    assert(solution.numPermsDISequence("DID") == 5);
    assert(solution.numPermsDISequence("D") == 1);
    assert(solution.numPermsDISequence("III") == 1);    // only the sorted order
    assert(solution.numPermsDISequence("IID") == 3);    // 3 is third; pick the last of 0, 1, 2
    assert(solution.numPermsDISequence("ID") == 2);     // 0 2 1 and 1 2 0
    assert(solution.numPermsDISequence("IDID") == 16);  // up-down arrangements of 5 items
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, for rows of length 1 to n+1. O(n) space.

## Common pitfalls

1. **Multiplying in `int`.** `int c = a * b % MOD;` overflows before `%` runs. **Fix:** make one factor `long long`. In the same way, `(a + b + c) % MOD` can overflow in `int` with three remainders.
2. **A negative remainder.** `(a - b) % MOD` is negative in C++ when `a < b`. With remainders, `a < b` can happen even if the true difference is positive. **Fix:** `(a - b + MOD) % MOD`.
3. **Integer division in probability.** `1 / 8` is 0. **Fix:** write `1.0 / 8`.
4. **Counting one object twice.** In "distinct" problems, two different choices can build the same result. **Fix:** name the one single way each object is built, or subtract the repeats.
5. **Wrong loop order.** With coins in the outer loop you ignore order. With the total outside, each order counts. **Fix:** decide first whether `1+2` and `2+1` are different.
6. **Forgetting the cost of the step.** `E(s) = sum of p * E(next)` with end value 0 gives 0 everywhere. **Fix:** add the 1 for the current turn.

## Practice list

- [ ] [Count Number of Texts](https://leetcode.com/problems/count-number-of-texts/) (LeetCode 2266, Medium): the last letter uses 1 to 3 or 4 equal key presses.
- [ ] [Number of People Aware of a Secret](https://leetcode.com/problems/number-of-people-aware-of-a-secret/) (LeetCode 2327, Medium): count new people each day and keep a window of sharers.
- [ ] [Airplane Seat Assignment Probability](https://leetcode.com/problems/airplane-seat-assignment-probability/) (LeetCode 1227, Medium): write the equation for small n and find the pattern.
- [ ] [Number of Ways to Stay in the Same Place After Some Steps](https://leetcode.com/problems/number-of-ways-to-stay-in-the-same-place-after-some-steps/) (LeetCode 1269, Hard): you never need a position beyond half the steps, because you must walk back.
- [ ] [Number of Distinct Roll Sequences](https://leetcode.com/problems/number-of-distinct-roll-sequences/) (LeetCode 2318, Hard): the state is the last two rolls.
- [ ] [Number of Music Playlists](https://leetcode.com/problems/number-of-music-playlists/) (LeetCode 920, Hard): the state is the length and the number of different songs.
- [ ] [Count All Valid Pickup and Delivery Options](https://leetcode.com/problems/count-all-valid-pickup-and-delivery-options/) (LeetCode 1359, Hard): insert one new pair into the smaller arrangement.

## Interview questions

<details>
<summary><strong>Q1. Why may you take the modulus in the middle of the calculation?</strong></summary>

The remainder of a sum or product depends only on the remainders of its parts. So reducing early gives the same final remainder and keeps numbers small. This is not true for division, where I need a modular inverse. It also means I cannot compare two reduced counts to see which real count is bigger.

</details>

<details>
<summary><strong>Q2. How do you know that your recurrence counts every object exactly once?</strong></summary>

I split the objects by their last step, such as the last die. Each object has exactly one, so it is in exactly one group. If different step sequences can build the same object, as in distinct subsequences, I must remove the repeats.

</details>

<details>
<summary><strong>Q3. When do you compute a probability forward, and when backward?</strong></summary>

Forward, when I want the chance of ending in certain places from one start. Backward, when the end states have known values. Backward also fits expected values, because "steps still to go" depends only on the current state.

</details>

<details>
<summary><strong>Q4. Your state can move back to earlier states. What do you do for an expected value?</strong></summary>

For a self-loop I move the term to the left side. For "restart from zero" I write every value as `a + b * E(0)`. In general it is a linear system: I use Gaussian elimination or repeat the updates until they settle.

</details>
