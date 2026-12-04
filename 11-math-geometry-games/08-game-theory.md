# Game Theory

> **Level:** Advanced · **Priority:** T2 · **Time:** 300 min · **Read first:** [Dynamic programming from zero](../09-dynamic-programming/01-dp-from-zero.md), [Bit manipulation](../05-core-patterns/17-bit-manipulation.md) · **Next:** [Gaussian elimination and XOR basis](09-gaussian-elimination-and-xor-basis.md)

Game problems have two players who take turns, and both play as well as possible. You learn to say who wins, by how much, and how to handle games that can go on forever.

## Quick revision

- A **position** (or state) is everything that decides the rest of the game, including whose turn it is if that matters.
- A position is **winning** if the player to move can force a win. It is **winning** exactly when **some** move leads to a losing position.
- It is **losing** exactly when **every** move leads to a winning position. This includes having no move, when the rule is "cannot move, you lose".
- **Points game:** store `dp = my score minus the other score`. Then `dp(state) = max(gain - dp(next))`.
- **Minimax:** you pick the largest result, and the opponent picks the smallest.
- **Alpha-beta pruning** skips branches that cannot change the minimax result.
- **Huge limits** (n up to 2^31): solve small cases, guess a rule, then prove it. Parity (even or odd) is a common rule.
- **Nim:** the player to move loses exactly when the XOR of all pile sizes is 0.
- **mex** of a set is the smallest integer from 0 upwards that is not in it.
- **Grundy number:** `g(state) = mex of g(next states)`. It is 0 exactly for losing positions.
- **Independent parts:** XOR their Grundy numbers. Both players must have the same moves, and a player who cannot move loses.
- **Few items, each used once** (about 20): memoize on a bitmask of used items.
- **Positions can repeat:** plain recursion fails. Use **retrograde analysis**: start at finished positions and work backwards. What stays unknown is a draw.

## How to recognize it

Ask these questions. If all four answers are yes, treat the problem as a two player game.

1. Do **two players take turns**?
2. Can both see everything, with **no luck**?
3. Do both **play optimally**, which means each makes the best possible choice for their own goal?
4. Is the question **who wins**, or **what score** a player gets?

| Words in the problem | What they tell you |
|---|---|
| "both players play optimally", "can the first player force a win" | Game theory |
| "the player who cannot make a move loses" | Win and lose states |
| "return true if you win", and n up to about 2 billion | Find a formula from small cases |
| "remove a square number", "choose a divisor", with n up to about 100,000 | Win and lose DP over the number |
| "take from the beginning or the end" | Score difference DP on an interval `[l, r]` |
| "take the first 1, 2 or 3", "the first X remaining" | Score difference DP on the start index, plus any limit that changes |
| "higher score wins", "maximum stones Alice can get" | Score difference DP, or "total minus what the opponent gets" |
| "several piles, pick one pile each turn" | Nim, or Grundy numbers if the moves are limited |
| "cannot reuse numbers", at most about 20 of them | Memo on a bitmask |
| "if a position repeats, it is a draw" | Retrograde analysis |
| several parts, no score, and a turn moves in one part | Grundy numbers and XOR |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Dice, shuffled cards, random moves | [Counting and probability DP](../09-dynamic-programming/14-counting-and-probability-dp.md) | You average over chances. You do not pick the best or the worst. |
| Only one person makes choices | [1D DP](../09-dynamic-programming/02-one-dimensional-dp.md) or [greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) | Nobody works against you. |
| The other player follows a fixed rule | [Simulation](../02-arrays-strings-hashing/06-simulation-and-enumeration.md), or DP over your choices | The opponent has no choice, so there is nothing to minimize. |
| A judge holds a hidden value and you ask questions | [Interactive problems](../05-core-patterns/23-interactive-problems.md) | The goal is to learn the value with few questions. |
| "Maximize the minimum", with no turns | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | The words sound like minimax, but one person decides everything. |
| Take from both ends, but you take all k items yourself | [Fixed sliding window](../05-core-patterns/04-sliding-window-fixed.md) | The items you leave behind form one window. |

## 1. The idea in plain English

You and a friend take turns removing 1 or 2 sweets from a bowl. Whoever takes the last sweet wins. You do not hope that your friend makes a mistake. You ask: "Is there a move after which my friend cannot win, whatever they do?"

Work from the smallest bowl upwards.

| Sweets | You can leave | Result for the player to move | Why |
|---|---|---|---|
| 0 | nothing | lose | The other player just took the last sweet |
| 1 | 0 | win | 0 is a losing bowl for your friend |
| 2 | 1, 0 | win | Leave 0 |
| 3 | 2, 1 | lose | Both bowls you can leave are winning for your friend |
| 4 | 3, 2 | win | Leave 3 |
| 5 | 4, 3 | win | Leave 3 |
| 6 | 5, 4 | lose | Both are winning for your friend |

The losing bowls are 0, 3 and 6. The main idea of the chapter: **you win if you can hand your opponent a losing position.**

## 2. Win and lose states

- A **terminal** position is one where the game is over.
- A position is **winning** if the player to move can force a win against every reply.
- A position is **losing** if the other player can force a win.

In a game that always ends, with no draws, every position is exactly one of the two. The rules build the answer from the end of the game:

1. A terminal position gets its result from the rules. Under **normal play** (the player who cannot move loses), it is losing.
2. If **at least one** move leads to a losing position, this position is winning. You make that move.
3. If **all** moves lead to winning positions, this position is losing. Whatever you do, your opponent can force a win.

In code, fill a table from the smallest position upwards, or use recursion with a memo. [P7](#p7-stone-game-iv-leetcode-1510-hard) shows the table, and [P10](#p10-can-i-win-leetcode-464-medium) shows the recursion. The cost is the number of positions times the number of moves from each one.

## 3. Minimax and score difference DP

**Minimax** means that one player picks the largest result and the other player picks the smallest. Say you choose a box, and then your opponent chooses which number in that box you get.

```text
                 you (take the max)
                /                  \
     opponent (min)            opponent (min)
       /       \                 /       \
      3         5               2         9
```

The opponent would give you 3 from the left box and 2 from the right box. So you choose the left box and get 3. The 9 is a trap: your opponent never gives it to you.

### Score difference

When players collect points over many turns, store one number:

> `dp(state)` = (points the player to move still gets) - (points the other player still gets), when both play optimally.

```text
dp(state) = max over all moves of ( gain of the move - dp(next state) )
```

**Why minus?** After your move, your opponent is the player to move. So `dp(next state)` is *their* lead over you. Seen from your side, it has the opposite sign. This lets one function serve both players, because both want to make their own lead as large as possible.

Tiny example: the row is `[3, 10, 4]`, and each turn takes 1 or 2 numbers from the front. Fill from the end.

| Start index | Take 1 | Take 2 | dp |
|---|---|---|---|
| 3 (empty) | | | 0 |
| 2 | 4 - 0 = 4 | | 4 |
| 1 | 10 - 4 = 6 | 14 - 0 = 14 | 14 |
| 0 | 3 - 14 = -11 | 13 - 4 = 9 | 9 |

The first player leads by 9. The total is 17, so the first player gets `(17 + 9) / 2 = 13` and the second gets 4.

## 4. Alpha-beta pruning

**What it is:** minimax that stops looking at a branch as soon as the branch cannot change the answer.

**Tiny example:** use the tree above. The left box is worth 3 to you. In the right box, the first number is 2. The opponent takes the minimum, so the right box is worth **at most 2**. That is already worse than 3, so you never need to look at the 9.

- `alpha` is the value the maximizing player can already force somewhere above.
- `beta` is the value the minimizing player can already force.
- When `alpha >= beta`, stop. One of the players will never let the game reach this node.

**When it applies:** large game trees, as in board game programs. Interview problems usually repeat states, so DP is normal.

```cpp compile
// The leaves of a full binary game tree, left to right. Needs: lo < hi, and
// the number of leaves in [lo, hi) is a power of two.
int alphaBeta(const vector<int>& leaves, int lo, int hi, bool maximizing,
              int alpha, int beta, int& visited) {
    if (hi - lo == 1) {
        visited++;
        return leaves[lo];
    }
    int mid = (lo + hi) / 2;
    int best = maximizing ? INT_MIN : INT_MAX;
    for (auto [from, to] : {make_pair(lo, mid), make_pair(mid, hi)}) {
        int value = alphaBeta(leaves, from, to, !maximizing, alpha, beta, visited);
        if (maximizing) {
            best = max(best, value);
            alpha = max(alpha, best);
        } else {
            best = min(best, value);
            beta = min(beta, best);
        }
        if (alpha >= beta) break;  // the other branches cannot change the final answer
    }
    return best;
}
```

On the tree above, `alphaBeta({3, 5, 2, 9}, 0, 4, true, INT_MIN, INT_MAX, visited)` returns 3 after visiting 3 leaves. If the right box came first, it would visit all 4. The order of the moves matters. With `b` moves per turn and depth `d`, plain minimax visits `b^d` leaves. Alpha-beta with the best moves first visits about `b^(d/2)`. With the worst order it skips nothing. If you mix it with memoization, remember that a result cut off early is only a bound, not the exact value.

## 5. Parity and strategy arguments

Sometimes you can name the winner without computing any table. **Parity** means whether a number is even or odd.

**Parity decides.** A pile has `n` stones, and each turn removes an odd number of them. Whoever cannot move loses. Every move flips the pile between even and odd. The game ends only at 0. So from an odd pile the game has an odd number of moves, and the first player makes the last one. The first player wins exactly when `n` is odd, whatever anyone chooses.

**Keep a promise.** Find a property that your opponent must always break, and that you can always restore. A property you keep like this is called an **invariant**. [P1](#p1-nim-game-leetcode-292-easy) uses "the pile is a multiple of 4".

**Mirror the opponent.** Take two equal piles, where a turn removes stones from one pile. The second player copies every move on the other pile. The second player always has a reply, so the first player runs out of moves first.

With huge limits, look for such an argument.

## 6. Nim and XOR

**Nim:** there are several piles. A turn removes any positive number of stones from **one** pile. The player who takes the last stone wins.

**XOR** (written `^` in C++) compares numbers bit by bit. A result bit is 1 when an odd number of the inputs have a 1 there. The XOR of all pile sizes is called the **nim-sum**.

```text
pile 3    0 1 1
pile 4    1 0 0
pile 5    1 0 1
          -----
nim-sum   0 1 0   = 2, not zero
```

**Rule:** the player to move loses exactly when the nim-sum is 0.

### Why it works

You need three facts.

1. **The end has nim-sum 0.** All piles are empty. The player to move has lost.
2. **From nim-sum 0, every move gives a nonzero nim-sum.** You change one pile from `a` to a different value `b`. The new nim-sum is `0 ^ a ^ b`. That is 0 only if `a == b`.
3. **From a nonzero nim-sum `s`, some move gives 0.** Look at the highest 1 bit of `s`. Some pile `a` has a 1 in that bit. Then `a ^ s` is smaller than `a`: that bit turns from 1 to 0, and no higher bit changes. So you may reduce that pile to `a ^ s`, and the nim-sum becomes `s ^ s = 0`.

So a player facing a nonzero value can always hand back 0. A player facing 0 can never keep it. The game ends, and it ends at 0, so the player who keeps handing back 0 wins.

In the example, `s = 2`. The pile 3 has that bit, and `3 ^ 2 = 1`. Reduce the 3 to 1. Check: `1 ^ 4 ^ 5 = 0`.

## 7. Sprague-Grundy and mex

Nim's rule breaks when moves are limited, for example "take only 1, 3 or 4 stones". Grundy numbers repair it.

**mex** ("minimum excluded") of a set is the smallest integer from 0 upwards that is **not** in the set.

```text
mex {0, 1, 3} = 2
mex {1, 2}    = 0
mex {}        = 0
```

The **Grundy number** of a position is the mex of the Grundy numbers of all positions one move away. A terminal position has no moves, so its Grundy number is `mex {} = 0`.

With the moves "take 1 or 2":

| Stones | Grundy numbers one move away | Grundy number |
|---|---|---|
| 0 | none | 0 |
| 1 | {0} | 1 |
| 2 | {1, 0} | 2 |
| 3 | {2, 1} | 0 |
| 4 | {0, 2} | 1 |

A single position is losing **exactly when** its Grundy number is 0. If it is 0, no move reaches another 0, by the definition of mex. If it is not 0, then 0 is below it, so some move reaches a 0.

### Many independent parts

Now play on several piles at once. Each turn you pick **one** pile and move in it.

**Theorem (Sprague-Grundy):** the Grundy number of the whole game is the XOR of the Grundy numbers of the parts. In plain Nim, a pile of size `n` has number `n`.

The reason is a stronger form of the Nim proof. Mex gives two facts about a part with Grundy number `g`:

- You can move it to **every** number below `g`.
- You **cannot** move it to another position with number `g`.

Let `s` be the XOR of all the parts' numbers. Work up from the end of the game: say the claim holds for every position one move away. Then `s` is the mex of their XORs:

- No move keeps the total at `s`, because one part changes its number.
- Every `t` below `s` can be reached. Let `d = s ^ t`. The highest 1 bit of `d` is 1 in `s`, so some part has it in its number `g`. Then `g ^ d < g`. Move that part to `g ^ d`, and the total becomes `s ^ d = t`.

Totals above `s` do not change the mex.

The theorem needs all of these:

- The game is **impartial**: both players have the same moves from the same position. Chess is not impartial, because each side moves only its own pieces.
- Play is normal: the player who cannot move loses.
- The game always ends.
- The parts do not affect each other, and a turn moves in exactly one part.

**A move that splits a part.** Say the only move is to split one pile into two non-empty piles of different sizes. The Grundy number after a split is the XOR of the two new piles' numbers. For 3 stones the only split is 1 + 2. Piles of 1 and 2 cannot be split into different sizes, so both are 0. The only option for 3 is `0 ^ 0 = 0`, and `g(3) = mex {0} = 1`.

## 8. Games with cycles and draws

Say a token sits on a directed graph. Players take turns moving it along an edge. A player who cannot move loses.

```mermaid
graph LR
    A --> T
    B --> A
    C --> D
    D --> C
    D --> A
```

To solve `C` by recursion you need `D`, and to solve `D` you need `C`. The recursion never ends. Marking `C` as "in progress" and guessing a value does not work either: the guess depends on the path you came by, so the memo can store a wrong answer.

**Retrograde analysis** works backwards from the finished positions. Each position keeps a count of moves not yet proven bad.

1. Terminal positions are decided. Put them in a queue.
2. Take a decided position. Look at each **parent**: a position with a move into it.
3. If the child is **losing** for its mover, the parent is **winning**.
4. If the child is **winning** for its mover, the parent has one hope less. Lower its count. At 0, the parent is **losing**.
5. Each newly decided parent joins the queue.
6. Whatever is still undecided at the end is a **draw**.

| Take from queue | Parent | Effect |
|---|---|---|
| `T` (lose) | `A` | A can move to a losing node: A is win |
| `A` (win) | `B` | B's count goes 1 to 0: B is lose |
| `A` (win) | `D` | D's count goes 2 to 1: still unknown |
| `B` (lose) | none | |

`C` and `D` stay undecided. `D` will not move to `A`, because that hands the opponent a win. So both players move between `C` and `D` forever: a draw.

**Why unknown means draw:** an unknown position has no move to a losing child (or it would be a win). Not all of its children are winning (or it would be a loss). So it has a move to another unknown child. The mover can always take it, so the opponent cannot force a win. The mover cannot either: every move reaches an unknown position, where the opponent does the same, or a position the opponent wins.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

enum Result { Draw = 0, Win = 1, Lose = 2 };  // for the player to move

// next[u] lists the positions one move from u. No move means the mover loses.
vector<Result> solveGameGraph(const vector<vector<int>>& next) {
    int n = next.size();
    vector<vector<int>> parents(n);
    vector<int> movesLeft(n);
    vector<Result> result(n, Draw);
    queue<int> decided;
    for (int u = 0; u < n; u++) {
        movesLeft[u] = next[u].size();
        for (int v : next[u]) parents[v].push_back(u);
        if (next[u].empty()) {
            result[u] = Lose;
            decided.push(u);
        }
    }
    while (!decided.empty()) {
        int child = decided.front();
        decided.pop();
        for (int parent : parents[child]) {
            if (result[parent] != Draw) continue;  // already decided
            if (result[child] == Lose) {
                result[parent] = Win;
            } else if (--movesLeft[parent] == 0) {
                result[parent] = Lose;  // every move helps the opponent
            } else {
                continue;
            }
            decided.push(parent);
        }
    }
    return result;
}

int main() {
    // 0 = T, 1 = A, 2 = B, 3 = C, 4 = D
    vector<Result> r = solveGameGraph({{}, {0}, {1}, {4}, {3, 1}});
    assert(r[0] == Lose && r[1] == Win && r[2] == Lose);
    assert(r[3] == Draw && r[4] == Draw);
    assert(solveGameGraph({{0}})[0] == Draw);  // a self loop
    cout << "All tests passed\n";
}
```

The cost is O(positions + moves) time and space, because each position enters the queue at most once.

## 9. Solved problems

### P1. Nim Game ([LeetCode 292](https://leetcode.com/problems/nim-game/), Easy)

**Problem:** One pile has `n` stones (`1 <= n <= 2^31 - 1`). You move first, each turn removes 1 to 3 stones, and whoever takes the last stone wins. Can you win?

**Example:** `n = 4` gives `false`. Whatever you take, your friend takes the rest.

**Pattern:** Game theory

**How to recognize it:** Two players, one number, fixed tiny moves, and a huge limit. A table is too big, so there must be a rule.

**Brute force:** Fill a win and lose table up to `n`. O(n) time and space, which means about 2 billion entries.

**Key idea:** You lose exactly when `n` is a multiple of 4. From a multiple of 4, you take `t` and your friend takes `4 - t`, so you always face a multiple of 4, down to 0. From any other number, you take `n % 4` and hand your friend a multiple of 4.

**Dry run:** the small cases that suggest the rule.

| n | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| can leave | 0 | 0, 1 | 0, 1, 2 | 1, 2, 3 | 2, 3, 4 | 3, 4, 5 | 4, 5, 6 | 5, 6, 7 |
| result | win | win | win | lose | win | win | win | lose |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canWinNim(int n) {
        return n % 4 != 0;
    }
};

int main() {
    Solution solution;
    assert(!solution.canWinNim(4));
    assert(solution.canWinNim(1));
    assert(solution.canWinNim(2147483647));   // leaves remainder 3
    assert(!solution.canWinNim(2147483644));  // a multiple of 4
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space, one remainder.

**Follow-up:** "You may take 1 to `k` stones." You lose exactly when `n % (k + 1) == 0`, by the same two arguments.

### P2. Divisor Game ([LeetCode 1025](https://leetcode.com/problems/divisor-game/), Easy)

**Problem:** A number `n` (`1 <= n <= 1000`) is on a board. A turn picks a divisor `x` of `n` with `0 < x < n` and replaces `n` with `n - x`. Whoever cannot move loses. Does the first player win?

**Example:** `n = 3` gives `false`. The only move leaves 2, and the opponent then leaves 1, where you cannot move.

**Pattern:** Game theory, Invariants and parity

**How to recognize it:** A win or lose game on one number whose small answers alternate. That points to parity.

**Brute force:** A win and lose table that tries every divisor. O(n^2) time and O(n) space. It passes here.

**Key idea:** You win exactly when `n` is even. All divisors of an odd number are odd, and odd minus odd is even. So an odd number can only become even. From an even number, subtract 1 to get an odd one. The end, `n = 1`, is odd.

**Dry run:** on `n = 4`: you leave 3, the opponent must leave 2, you leave 1, and the opponent cannot move.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool divisorGame(int n) {
        return n % 2 == 0;
    }
};

int main() {
    Solution solution;
    assert(solution.divisorGame(2));
    assert(!solution.divisorGame(3));
    assert(!solution.divisorGame(1));  // no move at all
    assert(!solution.divisorGame(9));  // odd, although it has a divisor other than 1
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space, one parity check.

### P3. Nim (Classic, Easy)

**Problem:** Given pile sizes (each at least 0), play Nim from [section 6](#6-nim-and-xor). Does the first player win, and which move wins?

**Example:** `[2, 5, 6]` is a win. Reduce the 5 to 4.

**Pattern:** Game theory, Bit manipulation

**How to recognize it:** Several piles, one pile per turn, any amount from it, last stone wins.

**Brute force:** Memoize every combination of pile sizes. The number of states is the product of `size + 1` over all piles, which grows exponentially with the number of piles.

**Key idea:** Compute the nim-sum `s`. If it is 0, you lose. Otherwise find a pile where `pile ^ s < pile`, and shrink it to `pile ^ s`.

**Dry run:** on `[2, 5, 6]`, `s = 2 ^ 5 ^ 6 = 1`.

| Pile | pile ^ s | Smaller? |
|---|---|---|
| 2 | 3 | no, a pile cannot grow |
| 5 | 4 | yes: the move is 5 to 4, and `2 ^ 4 ^ 6 = 0` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int nimSum(const vector<int>& piles) {
    int sum = 0;
    for (int pile : piles) sum ^= pile;
    return sum;
}

// Returns {pile index, new size}, or {-1, -1} if the position is losing.
pair<int, int> winningMove(const vector<int>& piles) {
    int sum = nimSum(piles);
    if (sum == 0) return {-1, -1};
    for (int i = 0; i < (int)piles.size(); i++) {
        if ((piles[i] ^ sum) < piles[i]) return {i, piles[i] ^ sum};
    }
    return {-1, -1};  // never reached: some pile has the highest bit of sum
}

int main() {
    assert((winningMove({2, 5, 6}) == pair<int, int>{1, 4}));
    assert((winningMove({1, 2, 3}) == pair<int, int>{-1, -1}));  // nim-sum 0
    assert(nimSum({}) == 0);                                     // no piles: you lose
    assert((winningMove({1000000000}) == pair<int, int>{0, 0})); // take everything
    cout << "All tests passed\n";
}
```

**Complexity:** O(k) time for `k` piles, and O(1) extra space.

**Follow-up:** "Whoever takes the last stone **loses**" is called misere Nim. If some pile has 2 or more stones, you still win exactly when the nim-sum is not 0. If every pile has at most 1, you win exactly when the number of 1-piles is even.

### P4. Grundy numbers for a subtraction game (Classic, Medium)

**Problem:** This is a **subtraction game** with several piles (sizes at least 0, small enough for a table). A turn picks one pile and removes `t` stones, where `t` is in a given set of positive numbers. Whoever cannot move loses. Does the first player win?

**Example:** moves `{1, 3, 4}`, piles `[4, 5, 6]` is a win. Take 1 stone from the pile of 4.

**Pattern:** Game theory, 1D DP

**How to recognize it:** Nim with **limited moves**. The piles are independent and both players have the same moves, so use Grundy numbers.

**Brute force:** Win and lose search over all piles together. The state count is again the product of the pile sizes.

**Key idea:** Compute `g[s]` for one pile with a table. Then XOR `g[pile]` over all piles. Never XOR the sizes themselves.

**Dry run:** moves `{1, 3, 4}`.

| s | Reachable g values | g[s] |
|---|---|---|
| 0 | none | 0 |
| 1 | g0=0 | 1 |
| 2 | g1=1 | 0 |
| 3 | g2=0, g0=0 | 1 |
| 4 | g3=1, g1=1, g0=0 | 2 |
| 5 | g4=2, g2=0, g1=1 | 3 |
| 6 | g5=3, g3=1, g2=0 | 2 |
| 7 | g6=2, g4=2, g3=1 | 0 |

For `[4, 5, 6]` the XOR is `2 ^ 3 ^ 2 = 3`, so it is a win. Moving 4 to 3 gives `1 ^ 3 ^ 2 = 0`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// g[s] for s = 0..maxStones. moves holds the allowed take sizes, all positive.
vector<int> grundyTable(int maxStones, const vector<int>& moves) {
    vector<int> g(maxStones + 1, 0);
    for (int s = 1; s <= maxStones; s++) {
        vector<bool> seen(moves.size() + 1, false);  // so the mex is at most moves.size()
        for (int take : moves) {
            if (take <= s) seen[g[s - take]] = true;
        }
        while (seen[g[s]]) g[s]++;  // the first missing value
    }
    return g;
}

bool firstPlayerWins(const vector<int>& piles, const vector<int>& moves) {
    int largest = 0;
    for (int pile : piles) largest = max(largest, pile);
    vector<int> g = grundyTable(largest, moves);
    int total = 0;
    for (int pile : piles) total ^= g[pile];
    return total != 0;
}

int main() {
    vector<int> moves = {1, 3, 4};
    assert((grundyTable(7, moves) == vector<int>{0, 1, 0, 1, 2, 3, 2, 0}));
    assert(firstPlayerWins({4, 5, 6}, moves));
    assert(!firstPlayerWins({2, 7}, moves));  // both have g = 0, although 2 ^ 7 is not 0
    assert(!firstPlayerWins({}, moves));      // no piles, no move
    assert(!firstPlayerWins({1}, {2}));       // a stone that nobody can take
    assert(!firstPlayerWins({4, 6}, moves));  // g = 2 and 2
    cout << "All tests passed\n";
}
```

**Complexity:** O(M * m + k) time and O(M + m) space, for largest pile `M`, `m` moves and `k` piles.

**Follow-up:** "Piles can have 10^18 stones." Each value depends only on the previous `max move` values, and values are at most `m`. So that block of values must repeat, and the table is periodic from some point on. For `{1, 3, 4}` it repeats `0 1 0 1 2 3 2` from the start, so use `g[s % 7]`.

### P5. Predict the Winner ([LeetCode 486](https://leetcode.com/problems/predict-the-winner/), Medium)

**Problem:** Two players take turns taking a number from either end of `nums` and adding it to their score. `1 <= nums.length <= 20`, values are from 0 to 10^7. Does player 1 finish with at least as much as player 2?

**Example:** `[1, 5, 2]` gives `false`. Either first move uncovers the 5 for player 2.

**Pattern:** Game theory, Interval DP

**How to recognize it:** Scores, two players, and moves at both ends. What is left is always one interval.

**Brute force:** Try both ends at every turn without memory. O(2^n) time and O(n) stack. It passes for 20 numbers, but not for 500.

**Key idea:** `lead[l][r]` is the best score difference for the player to move on `nums[l..r]`. Taking the left end gives `nums[l] - lead[l+1][r]`. Taking the right end gives `nums[r] - lead[l][r-1]`. Player 1 succeeds when the whole row has a lead of at least 0.

**Dry run:** on `[1, 5, 2]`, shortest intervals first.

| Interval | Take left | Take right | lead |
|---|---|---|---|
| `[1]`, `[5]`, `[2]` | | | 1, 5, 2 |
| `[1, 5]` | 1 - 5 = -4 | 5 - 1 = 4 | 4 |
| `[5, 2]` | 5 - 2 = 3 | 2 - 5 = -3 | 3 |
| `[1, 5, 2]` | 1 - 3 = -2 | 2 - 4 = -2 | -2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool predictTheWinner(vector<int>& nums) {
        int n = nums.size();
        vector<vector<int>> lead(n, vector<int>(n, 0));
        for (int l = n - 1; l >= 0; l--) {  // lead[l + 1] must be ready
            lead[l][l] = nums[l];
            for (int r = l + 1; r < n; r++) {
                lead[l][r] = max(nums[l] - lead[l + 1][r], nums[r] - lead[l][r - 1]);
            }
        }
        return lead[0][n - 1] >= 0;  // a tie counts for player 1
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.predictTheWinner(nums); };
    assert(!run({1, 5, 2}));
    assert(run({1, 5, 233, 7}));
    assert(run({0}));            // a tie
    assert(run({3, 9, 1, 2}));   // taking the larger end, 3, would lose
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time and space, because each of about `n^2 / 2` intervals does constant work.

**Follow-up:** "Use less memory." One array of size `n` is enough, filled row by row.

### P6. Stone Game ([LeetCode 877](https://leetcode.com/problems/stone-game/), Medium)

**Problem:** There is an even number of piles in a row (2 to 500), with an odd total. Alice and Bob take a whole pile from either end, Alice first. Does Alice end with more stones?

**Example:** `[3, 7, 2, 3]` gives `true`. Alice can collect the 7 and one 3.

**Pattern:** Game theory, Invariants and parity

**How to recognize it:** The same game as P5, with two strange promises: an **even** count and an **odd** total. Such promises usually power a parity argument.

**Brute force:** The interval DP of P5. O(n^2) time and space. It is correct and fast enough, so offer it first.

**Key idea:** Alice always wins. Color the positions even and odd. The two color sums differ, because the total is odd. On Alice's turn an even number of piles is left, so the two ends have different colors, and she can take the color she wants. Then both ends have the other color, so Bob must take that one. Alice gets **every** pile of the richer color.

**Dry run:** on `[3, 7, 2, 3]`. Even positions hold `3 + 2 = 5`, odd ones `7 + 3 = 10`. Alice wants odd. She takes the right 3. Bob takes the left 3 or the 2. Either way the 7 is now at an end, and Alice takes it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool stoneGame(vector<int>& piles) {
        (void)piles;  // the promises in the statement are enough
        return true;
    }
};

int main() {
    Solution solution;
    vector<int> piles = {3, 7, 2, 3};
    assert(solution.stoneGame(piles));
    vector<int> smallest = {1, 2};
    assert(solution.stoneGame(smallest));
    vector<int> trap = {1, 100, 1, 1};  // the big pile is inside the row
    assert(solution.stoneGame(trap));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space for the answer.

**Follow-up:** "What if the count is odd?" The argument breaks. On `[3, 9, 2]` Alice must open the 9 for Bob. Use the DP.

### P7. Stone Game IV ([LeetCode 1510](https://leetcode.com/problems/stone-game-iv/), Hard)

**Problem:** One pile has `n` stones (`1 <= n <= 10^5`). A turn removes a positive square number of stones. Whoever cannot move loses. Does Alice, who starts, win?

**Example:** `n = 2` gives `false`. She must take 1, and Bob takes the last stone.

**Pattern:** Game theory, 1D DP

**How to recognize it:** Win or lose, one number, a list of allowed moves, and `n` small enough for a table.

**Brute force:** The same recursion without memory solves the same pile again and again, which takes exponential time.

**Key idea:** `win[s]` is true if some square `k * k <= s` leads to a losing `win[s - k * k]`.

**Dry run:** the losing values up to 8 are 0, 2, 5 and 7. For example 7 can only reach 6 (take 1) and 3 (take 4), and both are winning.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool winnerSquareGame(int n) {
        vector<bool> win(n + 1, false);
        for (int s = 1; s <= n; s++) {
            for (int k = 1; k * k <= s; k++) {
                if (!win[s - k * k]) {
                    win[s] = true;
                    break;
                }
            }
        }
        return win[n];
    }
};

int main() {
    Solution solution;
    assert(solution.winnerSquareGame(1));
    assert(!solution.winnerSquareGame(2));
    assert(!solution.winnerSquareGame(7));
    assert(!solution.winnerSquareGame(10));     // reaches only 9, 6 and 1, all winning
    assert(solution.winnerSquareGame(99856));   // 316 * 316: take everything
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * sqrt(n)) time, because `s` tries at most `sqrt(s)` squares. O(n) space.

**Follow-up:** "There are several piles." The table of booleans is not enough. Compute Grundy numbers with the squares as moves, and XOR them.

### P8. Stone Game III ([LeetCode 1406](https://leetcode.com/problems/stone-game-iii/), Hard)

**Problem:** Stones with values from -1000 to 1000 stand in a row (up to 50,000). Alice and Bob take turns taking the first 1, 2 or 3 stones, until none are left. Return `"Alice"`, `"Bob"` or `"Tie"` by total value.

**Example:** `[1, 2, 3, 7]` gives `"Bob"`. Any opening lets Bob finish ahead.

**Pattern:** Game theory, 1D DP

**How to recognize it:** Scores, both optimal, and moves only at the front. The state is just the start index.

**Brute force:** Try all 3 choices at every turn without memory. O(3^n) time and O(n) stack.

**Key idea:** `dp[i]` is the best lead for the player to move from index `i`. `dp[i] = max over k = 1..3 of (sum of the next k values - dp[i + k])`.

**Dry run:** on `[1, 2, 3, 7]`, with `dp[4] = 0`.

| i | Take 1 | Take 2 | Take 3 | dp[i] |
|---|---|---|---|---|
| 3 | 7 - 0 = 7 | | | 7 |
| 2 | 3 - 7 = -4 | 10 - 0 = 10 | | 10 |
| 1 | 2 - 10 = -8 | 5 - 7 = -2 | 12 - 0 = 12 | 12 |
| 0 | 1 - 12 = -11 | 3 - 10 = -7 | 6 - 7 = -1 | -1 |

`dp[0]` is below 0, so Bob wins.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string stoneGameIII(vector<int>& stoneValue) {
        int n = stoneValue.size();
        vector<int> dp(n + 1, 0);
        for (int i = n - 1; i >= 0; i--) {
            dp[i] = INT_MIN;  // not 0: every move may give a negative lead
            int gain = 0;
            for (int j = i; j < min(n, i + 3); j++) {
                gain += stoneValue[j];
                dp[i] = max(dp[i], gain - dp[j + 1]);
            }
        }
        if (dp[0] > 0) return "Alice";
        return dp[0] < 0 ? "Bob" : "Tie";
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> values) { return solution.stoneGameIII(values); };
    assert(run({1, 2, 3, 7}) == "Bob");
    assert(run({1, 2, 3, -9}) == "Alice");  // take three and leave the -9
    assert(run({1, 2, 3, 6}) == "Tie");
    assert(run({-5}) == "Bob");             // Alice is forced to take it
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with at most 3 choices per index. O(n) space.

**Follow-up:** "Use O(1) space." `dp[i]` reads only the next three entries, so keep a ring of 4 values.

### P9. Stone Game II ([LeetCode 1140](https://leetcode.com/problems/stone-game-ii/), Medium)

**Problem:** Alice and Bob take all stones of the first `X` remaining piles, where `1 <= X <= 2M`. Then `M` becomes `max(M, X)`. `M` starts at 1 and Alice starts. Up to 100 piles. How many stones can Alice get?

**Example:** `[2, 7, 9, 4, 4]` gives `10`.

**Pattern:** Game theory, Prefix sum

**How to recognize it:** Moves at the front again, but the allowed moves **change**. So `M` must be part of the state.

**Brute force:** Try every sequence of choices. It is exponential in the number of piles.

**Key idea:** The stones left are shared between the two players. So `best(i, M) = suffix[i] - min over X of best(i + X, max(M, X))`, where `suffix[i]` is the total from pile `i` to the end. You leave the opponent the state that is worst for them. If `2M` covers all remaining piles, take everything.

**Dry run:** on `[2, 7, 9, 4, 4]`, suffix sums are `26, 24, 17, 8, 4`.

| State (i, M) | Opponent gets, for X = 1, 2 | best = suffix[i] - minimum |
|---|---|---|
| (2, 2), (3, 2) | take all | 17, 8 |
| (3, 1), (4, 2) | take all | 8, 4 |
| (2, 1) | (3,1) = 8, (4,2) = 4 | 17 - 4 = 13 |
| (1, 1) | (2,1) = 13, (3,2) = 8 | 24 - 8 = 16 |
| (0, 1) | (1,1) = 16, (2,2) = 17 | 26 - 16 = 10 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int stoneGameII(vector<int>& piles) {
        int n = piles.size();
        vector<int> suffix(n + 1, 0);
        for (int i = n - 1; i >= 0; i--) suffix[i] = suffix[i + 1] + piles[i];
        vector<vector<int>> memo(n, vector<int>(n, -1));
        return best(0, 1, suffix, memo);
    }

private:
    // Most stones the player to move can get from piles i and later.
    int best(int i, int m, const vector<int>& suffix, vector<vector<int>>& memo) {
        int n = memo.size();
        if (i + 2 * m >= n) return suffix[i];  // take everything
        if (memo[i][m] != -1) return memo[i][m];
        int opponent = INT_MAX;
        for (int x = 1; x <= 2 * m; x++) {
            opponent = min(opponent, best(i + x, max(m, x), suffix, memo));
        }
        return memo[i][m] = suffix[i] - opponent;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> piles) { return solution.stoneGameII(piles); };
    assert(run({2, 7, 9, 4, 4}) == 10);
    assert(run({1, 2, 3, 4, 5, 100}) == 104);
    assert(run({5}) == 5);
    assert(run({1, 100}) == 101);  // X = 2 takes both
    assert(run({1, 1, 100}) == 2);  // taking two piles beats taking one
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time at most: about `n^2` states, each trying up to `n` values of `X`. O(n^2) space, and O(n) stack.

### P10. Can I Win ([LeetCode 464](https://leetcode.com/problems/can-i-win/), Medium)

**Problem:** Players take turns picking an unused integer from 1 to `m` (`m <= 20`) and adding it to a shared total. Whoever first makes the total reach or pass `target` (0 to 300) wins. Can the first player force a win?

**Example:** `m = 10, target = 11` gives `false`. The opponent wins at once: with 10, or, if you took the 10, with any number.

**Pattern:** Game theory, Bitmask DP

**How to recognize it:** Each number is used once and `m <= 20`. The position is the **set** of used numbers.

**Brute force:** Try every order of picks without memory. O(m * m!) time: about `m!` orders, with a loop of `m` in each call.

**Key idea:** The set of used numbers also fixes the total and whose turn it is. So one bitmask (bit `x - 1` says that `x` is used) is the whole state: about a million states. Handle two cases first. A target of 0 counts as already won. If `1 + 2 + ... + m < target`, nobody can win.

**Dry run:** `m = 3, target = 5`. Pick 1, so 4 is left. If the opponent picks 2, you pick 3 and win. If the opponent picks 3, you pick 2 and win. So 1 is a winning move.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canIWin(int maxChoosableInteger, int desiredTotal) {
        int m = maxChoosableInteger;
        if (desiredTotal <= 0) return true;
        if (m * (m + 1) / 2 < desiredTotal) return false;
        vector<char> memo(1 << m, 0);  // 0 unknown, 1 winning, 2 losing
        return wins(0, desiredTotal, m, memo);
    }

private:
    bool wins(int used, int remaining, int m, vector<char>& memo) {
        if (memo[used] != 0) return memo[used] == 1;
        bool result = false;
        for (int x = 1; x <= m && !result; x++) {
            int bit = 1 << (x - 1);
            if (used & bit) continue;
            // Either x finishes the game now, or it leaves a losing position.
            result = x >= remaining || !wins(used | bit, remaining - x, m, memo);
        }
        memo[used] = result ? 1 : 2;
        return result;
    }
};

int main() {
    Solution solution;
    assert(!solution.canIWin(10, 11));
    assert(solution.canIWin(10, 0));
    assert(!solution.canIWin(3, 4));
    assert(solution.canIWin(3, 5));
    assert(!solution.canIWin(10, 100));  // the sum is only 55
    // The target is the whole sum, so the last of the m picks wins.
    assert(!solution.canIWin(20, 210));
    assert(solution.canIWin(19, 190));
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^m * m) time and O(2^m) space.

**Edge cases:** the two early returns. Without the second, running out of numbers would count as a loss for someone, although nobody wins.

### P11. Cat and Mouse ([LeetCode 913](https://leetcode.com/problems/cat-and-mouse/), Hard)

**Problem:** On an undirected graph (3 to 50 nodes), a mouse starts at node 1 and moves first. A cat starts at node 2. Each turn a player must move along one edge, and the cat may not enter node 0, the hole. The mouse wins at the hole, the cat wins by sharing the mouse's node, and a repeated position (same nodes, same player to move) is a draw. Both can always move. Return 1 (mouse), 2 (cat) or 0 (draw).

**Example:** `[[1,3],[0],[3],[0,2]]` gives `1`: the mouse steps from 1 straight into the hole.

**Pattern:** Retrograde game analysis

**How to recognize it:** A game on a graph where pieces can walk back and forth, and a repeat means draw. The positions form cycles.

**Brute force:** Search the game tree until a position repeats. That is exponential, and a simple memo can give wrong answers ([section 8](#8-games-with-cycles-and-draws)).

**Key idea:** The state is `(mouse, cat, turn)`, so at most `50 * 50 * 2` states. Mark the finished states and spread results backwards. The parents of a state are found by undoing one move of the player who just moved.

**Dry run:** on the example. "M" or "C" says whose turn it is.

| Decided state (mouse, cat, turn) | Parent | Effect |
|---|---|---|
| (0, 2, C), mouse wins | (1, 2, M) | the mouse moves there: mouse wins |
| (0, 2, C) | (3, 2, M) | mouse wins |
| (1, 2, M), mouse wins | (1, 3, C) | the cat's only move is 3 to 2 (not 0). Count 1 to 0: mouse wins |

The start `(1, 2, M)` is decided in the first row.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int catMouseGame(vector<vector<int>>& graph) {
        const int MOUSE = 0, CAT = 1;  // whose turn
        const int DRAW = 0, MOUSE_WINS = 1, CAT_WINS = 2;
        int n = graph.size();
        // indexes: [mouse node][cat node][turn]
        vector<vector<array<int, 2>>> result(n, vector<array<int, 2>>(n));
        auto movesLeft = result;
        queue<array<int, 3>> decided;
        auto decide = [&](int m, int c, int turn, int winner) {
            result[m][c][turn] = winner;
            decided.push({m, c, turn});
        };
        for (int m = 0; m < n; m++) {
            for (int c = 1; c < n; c++) {  // the cat is never in the hole
                movesLeft[m][c][MOUSE] = graph[m].size();
                movesLeft[m][c][CAT] = (int)graph[c].size() - (int)count(graph[c].begin(), graph[c].end(), 0);
                for (int turn : {MOUSE, CAT}) {
                    if (m == 0) decide(m, c, turn, MOUSE_WINS);
                    else if (m == c) decide(m, c, turn, CAT_WINS);
                }
            }
        }
        while (!decided.empty()) {
            auto [m, c, turn] = decided.front();
            decided.pop();
            int winner = result[m][c][turn];
            int mover = 1 - turn;  // the player who moved into this state
            int moverWins = mover == MOUSE ? MOUSE_WINS : CAT_WINS;
            for (int from : graph[mover == MOUSE ? m : c]) {  // undirected, so this undoes a move
                int pm = mover == MOUSE ? from : m;
                int pc = mover == CAT ? from : c;
                if (pc == 0 || result[pm][pc][mover] != DRAW) continue;
                // One winning move is enough. Otherwise wait until every move has failed.
                if (winner == moverWins || --movesLeft[pm][pc][mover] == 0) {
                    decide(pm, pc, mover, winner);
                }
            }
        }
        return result[1][2][MOUSE];
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<vector<int>> graph) { return solution.catMouseGame(graph); };
    assert(run({{2, 5}, {3}, {0, 4, 5}, {1, 4, 5}, {2, 3}, {0, 2, 3}}) == 0);
    assert(run({{1, 3}, {0}, {3}, {0, 2}}) == 1);
    assert(run({{2}, {2}, {0, 1}}) == 2);  // the mouse's only move is onto the cat
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * E) time for `E` edges, so at most O(n^3): each decided state looks at the neighbors of one node. O(n^2) space.

## Common pitfalls

1. **Adding the opponent's value.** `gain + dp(next)` assumes your opponent plays for you. Write `gain - dp(next)`.
2. **Greedy choices.** On `[3, 9, 1, 2]`, taking the larger end (3) opens the 9. Taking the 2 wins. Compare all moves with DP.
3. **Starting `best` at 0.** With negative values every move can be negative, as with the single stone `[-5]`. Start at `INT_MIN`, or at the first move.
4. **XOR of the wrong thing.** With moves `{1, 3, 4}`, piles `[2, 7]` are losing, but `2 ^ 7` is not 0. A true or false per pile is not enough either, because two winning piles can give either result. XOR the Grundy numbers.
5. **A state that misses something.** In Stone Game II the answer depends on `M`, not only on the index. Ask: "Do two visits with this key always have the same future?"
6. **Memoized DFS on a cyclic game.** A guess for an unfinished state depends on the path. Use retrograde analysis.
7. **Assuming the end rule.** "Cannot move loses" and "takes the last stone loses" give different answers. Read which one the problem uses.

## Practice list

- [ ] [Find the Winning Player in Coin Game](https://leetcode.com/problems/find-the-winning-player-in-coin-game/) (LeetCode 3222, Easy): count how many turns are possible, then check parity.
- [ ] [Vowels Game in a String](https://leetcode.com/problems/vowels-game-in-a-string/) (LeetCode 3227, Medium): think about whether the total number of vowels is zero, odd or even.
- [ ] [Remove Colored Pieces if Both Neighbors are the Same Color](https://leetcode.com/problems/remove-colored-pieces-if-both-neighbors-are-the-same-color/) (LeetCode 2038, Medium): one player's moves never change the other's, so count each.
- [ ] [Game of Nim](https://leetcode.com/problems/game-of-nim/) (LeetCode 1908, Medium, Premium): the XOR of all piles.
- [ ] [Flip Game II](https://leetcode.com/problems/flip-game-ii/) (LeetCode 294, Medium, Premium): win and lose memo, then try Grundy numbers with splitting.
- [ ] [Stone Game VII](https://leetcode.com/problems/stone-game-vii/) (LeetCode 1690, Medium): interval score difference with prefix sums.
- [ ] [Guess Number Higher or Lower II](https://leetcode.com/problems/guess-number-higher-or-lower-ii/) (LeetCode 375, Medium): minimize over your guess the worst of the two sides.
- [ ] [Chalkboard XOR Game](https://leetcode.com/problems/chalkboard-xor-game/) (LeetCode 810, Hard): a parity argument on the count of numbers.
- [ ] [Stone Game VIII](https://leetcode.com/problems/stone-game-viii/) (LeetCode 1872, Hard): a move is worth a prefix sum, so scan from the back.
- [ ] [Cat and Mouse II](https://leetcode.com/problems/cat-and-mouse-ii/) (LeetCode 1728, Hard): the same state idea on a grid, with a limit on turns.

## Interview questions

<details>
<summary><strong>Q1. Why do you subtract the value of the next state in score DP?</strong></summary>

The value is the lead of the player to move. After my move that player is my opponent, so their lead counts against me. My total lead is my gain minus their lead.

</details>

<details>
<summary><strong>Q2. Why does XOR solve Nim?</strong></summary>

The end position has XOR 0. From XOR 0, changing one pile always makes it nonzero. From a nonzero XOR, I can shrink a pile that has the highest set bit and make it 0 again. So the player who can restore 0 makes the last move.

</details>

<details>
<summary><strong>Q3. Can you use Grundy numbers for Stone Game III?</strong></summary>

No. Grundy numbers answer who makes the last move in an impartial game. Stone Game III is decided by total score, so I use score difference DP.

</details>

<details>
<summary><strong>Q4. How do you handle a game where positions can repeat?</strong></summary>

I start from the finished positions and work backwards. A parent is won as soon as one child is lost for the opponent. It is lost when a counter shows that all its moves go to positions won by the opponent. Positions never decided are draws.

</details>
