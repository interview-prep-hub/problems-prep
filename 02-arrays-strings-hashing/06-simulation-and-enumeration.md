# Simulation, Enumeration and Brainteasers

> **Level:** Intermediate · **Priority:** T2 · **Time:** 270 min · **Read first:** [Matrix problems](05-matrix-problems.md), [Hash tables from zero](03-hash-tables-from-zero.md) · **Next:** [String parsing and log processing](07-string-parsing-and-log-processing.md)

Some problems need no famous algorithm. You follow the rules exactly, or try every candidate in a smart way, or notice one fact that makes the answer short. You will learn to tell these cases apart.

## Quick revision

- **Simulation** means doing exactly what the statement says, step by step.
- Before coding, write down the **state** (everything you must remember), the **change** made by one step, and the **stop** rule.
- Check the cost: number of steps times cost of one step. If it is too big, look for a repeat or a formula.
- For turning, store directions as arrays in clockwise order. Turn right is `(d + 1) % 4`. Turn left is `(d + 3) % 4`.
- If all cells change **at the same time**, read from the old copy or mark first and change later.
- If the next state depends only on the current state and there are finitely many states, the process **must repeat**.
- To skip ahead: if the state at step `t` was first seen at step `s`, the cycle length is `L = t - s`. The state at step `n >= s` equals the state at step `s + (n - s) % L`.
- **Enumeration** means trying all candidates. Choose **what** to loop over so that the count is small.
- Often you can loop over all unknowns but one, and compute the last one.
- For triples `i < j < k` where `i` and `k` are each tested only against `j`, **fix the middle**: count both sides, then multiply.
- An **invariant** is something that no move can change. **Parity** (odd or even) is the most common one.
- For a brainteaser, solve tiny cases first, guess the pattern, then prove it.
- In a **constructive** problem you build any valid answer. Find one simple shape that always works.

## How to recognize it

This chapter holds three tools. Check them in this order.

**Simulate** if all of these are yes:

1. Does the statement say exactly what happens at every step, with no choice for you?
2. Can you store everything that a step needs?
3. Is the total work (steps times cost per step) small enough? If not, can you skip steps by finding a repeat?

**Enumerate** if all of these are yes:

1. Can you list the candidates, for example every pair, every middle index or every possible answer?
2. After choosing well what to loop over, is the number of candidates small enough?
3. Is one candidate cheap to check?

**Think first** (brainteaser or constructive) if one of these is yes:

1. Is the input tiny but huge in value, such as one number `n` up to 10^9?
2. Does the process look long or full of choices, while the answer is only yes or no, or one number?
3. Does the problem accept **any** valid answer?

| Words or shapes in the problem | What they tell you |
|---|---|
| "execute the commands in order", "each second", "each day" | Simulation |
| "turn left", "turn right", "facing north" | Direction arrays |
| "all at the same time", "simultaneously" | Compute the new state from the old one |
| "repeats forever", "after n days" with n up to 10^9 | The states repeat: find the cycle |
| "until the board is stable", "until no more moves" | Loop while something changed |
| count triplets where `i` and `k` each depend only on `j` | Fix the middle index |
| values up to 100 but a very long array | Loop over values with their counts |
| "toggle", "swap", "flip", and only the final result matters | Count how many times, then use parity |
| "both play optimally", but one player's moves never change the other's | Count each player's moves |
| "minimum and maximum number of moves" with 2 or 3 items | Small case analysis |
| "return any such array", "if there are several answers" | Constructive |
| objects on a line move at one speed and destroy each other when they meet | Go in position order and keep the waiting ones on a stack |
| count palindromes that are squares of palindromes, up to 10^18 | Loop over the first half of the root and mirror it |

[Constraints tell you the algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md) shows how to turn limits into an allowed running time.

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "minimum number of steps" and you choose each move | [BFS shortest path patterns](../08-graphs/04-bfs-shortest-path-patterns.md) | There are choices, so you must search the states, not follow one path. |
| "maximum score" over a long chain of choices | [Dynamic programming](../09-dynamic-programming/01-dp-from-zero.md) | Trying every chain is exponential, but the sub-answers repeat. |
| Two players, and a move changes what the other can do | [Game theory](../11-math-geometry-games/08-game-theory.md) | You cannot count the two players separately. |
| Every subset, with n about 40 | [Meet in the middle](../06-recursion-backtracking-greedy/08-meet-in-the-middle.md) | 2^40 is too many, but two halves of 2^20 are fine. |
| Count pairs with a given sum or difference in a long array | [Hashing patterns](04-hashing-patterns.md) | A hash map finds the partner without a second loop. |
| Many range updates, values read at the end | [Difference arrays](../05-core-patterns/07-difference-array-and-sweep-line.md) | Updating every cell of every range is too slow. |

## 1. The idea in plain English

A lamp is off. You press its switch `n` times. Is it on at the end?

- **Simulate:** press it `n` times in a loop and look at the lamp.
- **Think:** two presses cancel each other. So only "is `n` odd?" matters.

| Press | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Lamp | off | on | off | on | off | on |

Simulation costs O(n). The thought costs O(1). With `n = 5` use either. With `n` equal to 10^18, only the second one finishes.

**Enumeration** is the third tool: you try every candidate.

Always estimate the cost of the plain method first. If it fits the limits, write it.

## 2. Simulation: model the state

Take this story. A tank holds at most 10 litres. Each minute, some water is poured in, extra water spills, and then 3 litres leave (or all of it, if there is less). The pours are `[5, 9, 0, 1]`.

| Minute | Pour | After pouring (max 10) | After leaving |
|---|---|---|---|
| 1 | 5 | 5 | 2 |
| 2 | 9 | 10 (1 spills) | 7 |
| 3 | 0 | 7 | 4 |
| 4 | 1 | 5 | 2 |

Before you write any simulation, answer four questions:

1. **State:** what must you remember between steps? Here, one number: the water level.
2. **Step:** what changes in one step?
3. **Order:** what happens first? Pour, spill, then leave. A different order gives a different answer.
4. **Stop:** when is it over? After the last pour. In other problems it is "when nothing changes" or "when someone wins".

### Keep the state small

| You may think you need | Often it is enough to keep |
|---|---|
| The whole game board | A count for each row, column and diagonal |
| A big grid that marks the walls | A hash set of wall positions |
| A list of every past value | A running total or maximum |
| A queue of single people | The number of people waiting |

### Changes that happen at the same time

Rule: every cell takes the value of its left neighbor, all at once. The first cell keeps its value. For `[1, 2, 3]` the correct result is `[1, 1, 2]`.

```cpp snippet
// WRONG: a[2] reads the NEW a[1]. The result is [1, 1, 1].
for (int i = 1; i < (int)a.size(); i++) a[i] = a[i - 1];

// RIGHT: read from a copy of the old state.
vector<int> old = a;
for (int i = 1; i < (int)a.size(); i++) a[i] = old[i - 1];
```

If a copy costs too much memory, **mark** first and apply the marks in a second pass. [P12](#p12-candy-crush-leetcode-723-medium-premium) does this.

## 3. Direction vectors and turning

A robot faces one of four directions. Put them in arrays, **in clockwise order**, instead of writing four `if` blocks.

| d | Direction | dx | dy |
|---|---|---|---|
| 0 | North | 0 | +1 |
| 1 | East | +1 | 0 |
| 2 | South | 0 | -1 |
| 3 | West | -1 | 0 |

- Turn right: `d = (d + 1) % 4`.
- Turn left: `d = (d + 3) % 4`. Three right turns make one left turn. Do not write `(d - 1) % 4`, because in C++ it gives `-1` when `d` is 0.
- Turn around: `d = (d + 2) % 4`.
- Move one step: `x += dx[d]`, `y += dy[d]`.

On a **grid** with rows and columns, the row number grows **downwards**. So the same order (up, right, down, left) is `dr = {-1, 0, 1, 0}` and `dc = {0, 1, 0, -1}`.

Here is the state after each command of `"GGRGL"`, where `G` is one step forward:

```text
start        (0, 0) North
G            (0, 1) North
G            (0, 2) North
R            (0, 2) East
G            (1, 2) East
L            (1, 2) North
```

```cpp snippet
const int dx[4] = {0, 1, 0, -1}, dy[4] = {1, 0, -1, 0};
for (char c : instructions) {
    if (c == 'R') d = (d + 1) % 4;
    else if (c == 'L') d = (d + 3) % 4;
    else { x += dx[d]; y += dy[d]; }  // 'G'
}
```

You can also turn a direction stored as a pair `(dx, dy)`. With north as positive `y`, a right turn gives `(dy, -dx)` and a left turn gives `(-dy, dx)`. Check with north `(0, 1)`: right gives `(1, 0)`, which is east.

## 4. Finding a cycle and skipping ahead

A tiny machine changes a digit with the rule `x -> (x * x + 1) % 10`. It starts at 3. What is the value after 10^12 steps? Write the first steps:

| Step | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| Value | 3 | 0 | 1 | 2 | 5 | 6 | 7 | 0 | 1 |

At step 7 the value 0 comes back. It was first seen at step 1. The next value depends only on the current value, so from here on everything repeats.

```text
3 -> 0 -> 1 -> 2 -> 5 -> 6 -> 7
     ^                        |
     +------------------------+
tail: [3]      cycle: [0, 1, 2, 5, 6, 7], length 6
```

So `s = 1`, `t = 7` and `L = 6`. For step `n = 10^12`: `(n - 1) % 6 = 3`, so the answer is the value at step `1 + 3 = 4`, which is 5.

**Why a repeat must happen:** there are only 10 digits. Among 11 values, two must be equal.

**When you may use it:**

- The number of possible states is finite, and small enough to store.
- The next state depends **only** on the current state. If the rule also depends on, say, the step number modulo 3, then put that number inside the state.

The **tail** is the part before the cycle. For a **total** over many steps, store running totals too. The total is: the tail, plus (number of full cycles) times (sum of one cycle), plus the leftover part. In the example, the first 20 values sum to `3 + 3 * 21 + 0 = 66`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int nextValue(int x) { return (x * x + 1) % 10; }

// Value after n steps, starting from first (a digit).
int valueAfter(int first, long long n) {
    vector<int> seenAt(10, -1), history;
    int x = first;
    while (seenAt[x] == -1) {
        if ((long long)history.size() == n) return x;  // reached n before any repeat
        seenAt[x] = (int)history.size();
        history.push_back(x);
        x = nextValue(x);
    }
    int start = seenAt[x];
    int length = (int)history.size() - start;
    return history[start + (n - start) % length];
}

int main() {
    assert(valueAfter(3, 1000000000000LL) == 5);
    assert(valueAfter(3, 0) == 3);   // no steps
    assert(valueAfter(3, 7) == 0);   // the first repeat

    for (int first = 0; first < 10; first++) {  // compare with the plain loop
        int x = first;
        for (int n = 0; n < 60; n++) {
            assert(valueAfter(first, n) == x);
            x = nextValue(x);
        }
    }
    cout << "All tests passed\n";
}
```

This stores every state seen. To find a cycle with O(1) extra memory, use [fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md).

## 5. Enumeration: choose what to enumerate

**Enumeration** means listing every candidate and checking it. The skill is to pick a short list.

Example: count the triples `(a, b, c)` with `0 <= a, b, c <= limit` and `a + b + c = s`. For `limit = 2` and `s = 3` there are 7: the six orders of `(0, 1, 2)`, and `(1, 1, 1)`.

- **Loop over a, b and c:** O(limit^3).
- **Loop over a and b:** `c` must be `s - a - b`. Only check that it is in range. O(limit^2).
- **Loop over a:** now `b + c = s - a`. The valid `b` values form one range, so you can count them with a formula. O(limit).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long loopTwo(int limit, int s) {
    long long count = 0;
    for (int a = 0; a <= limit; a++)
        for (int b = 0; b <= limit; b++) {
            int c = s - a - b;  // no third loop: c is forced
            if (c >= 0 && c <= limit) count++;
        }
    return count;
}

long long loopOne(int limit, int s) {
    long long count = 0;
    for (int a = 0; a <= limit; a++) {
        int rest = s - a;
        int lowestB = max(0, rest - limit);  // so that c = rest - b is at most limit
        int highestB = min(limit, rest);     // so that c is at least 0
        count += max(0, highestB - lowestB + 1);
    }
    return count;
}

int main() {
    assert(loopTwo(2, 3) == 7 && loopOne(2, 3) == 7);
    assert(loopOne(2, 7) == 0);  // too large to reach
    assert(loopOne(0, 0) == 1);
    assert(loopTwo(6, 9) == loopOne(6, 9));
    cout << "All tests passed\n";
}
```

| Choice of what to loop over | Use it when | Cost |
|---|---|---|
| All unknowns but one, compute the last | An equation fixes the last one | Saves a factor of n |
| The answer itself, from small to large | Few possible answers, each cheap to check | answers x check |
| The small dimension | A grid with 4 rows and 10^5 columns | exponential only in 4 |
| The values, with a count for each | Values up to 100, array very long | about 100^2 for pairs |
| Divisors up to the square root | You need all divisors of one number | O(sqrt n) |
| Every `d`, then its multiples | You need divisor facts for all numbers up to n | O(n log n) |

The last row is fast because the inner loop runs about `n / d` times, and `n/1 + n/2 + ... + n/n` is about `n * ln n`.

## 6. Fix the middle of a triple

Count the triples `i < j < k` with `nums[i] < nums[j] < nums[k]` in `nums = [2, 1, 3, 4]`.

| Middle j | Value | Smaller on the left | Larger on the right | Triples |
|---|---|---|---|---|
| 0 | 2 | 0 | 2 | 0 |
| 1 | 1 | 0 | 2 | 0 |
| 2 | 3 | 2 | 1 | 2 |
| 3 | 4 | 3 | 0 | 0 |

The answer is 2: `(2, 3, 4)` and `(1, 3, 4)`.

**Why the middle?** Once `j` is fixed, the choice of `i` and the choice of `k` do not affect each other. Every good `i` can be paired with every good `k`, so you **multiply**. If you fix `i` instead, `j` and `k` still depend on each other. Each triple has exactly one middle, so nothing is counted twice.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long countIncreasingTriples(const vector<int>& nums) {
    int n = (int)nums.size();
    long long total = 0;
    for (int j = 0; j < n; j++) {
        long long smallerLeft = 0, largerRight = 0;
        for (int i = 0; i < j; i++) smallerLeft += nums[i] < nums[j];
        for (int k = j + 1; k < n; k++) largerRight += nums[k] > nums[j];
        total += smallerLeft * largerRight;
    }
    return total;
}

int main() {
    assert(countIncreasingTriples({2, 1, 3, 4}) == 2);
    assert(countIncreasingTriples({1, 2}) == 0);        // fewer than three items
    assert(countIncreasingTriples({5, 5, 5}) == 0);     // equal is not smaller
    assert(countIncreasingTriples({1, 2, 3, 4}) == 4);  // every choice of 3 from 4
    cout << "All tests passed\n";
}
```

This is O(n^2) instead of O(n^3). A [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) can answer the two side counts faster, for O(n log n) in total. If each side needs only a minimum or a maximum, [left and right scans](../05-core-patterns/22-left-and-right-scans.md) give O(n).

## 7. Brainteasers: invariants and parity

You have the numbers `[1, 2, 3, 4, 5]`. In one move you remove two numbers `a` and `b` and write `|a - b|`. Can the last number be 0?

One possible game:

| Remove | Write | Numbers | Sum |
|---|---|---|---|
| start | | `[1, 2, 3, 4, 5]` | 15 |
| 5, 4 | 1 | `[1, 2, 3, 1]` | 7 |
| 3, 2 | 1 | `[1, 1, 1]` | 3 |
| 1, 1 | 0 | `[1, 0]` | 1 |
| 1, 0 | 1 | `[1]` | 1 |

The sum is always odd. This is not luck. For `a >= b`, a move replaces `a + b` with `a - b`. The sum drops by `2b`, which is even. So the **parity** of the sum is an **invariant**: no move can change it. It starts odd, so the last number is odd. It can never be 0.

An invariant proves that something is **impossible**. It does not prove that something is possible. For that you must also show the moves that reach it.

How to attack a brainteaser:

1. Solve `n = 1, 2, 3, ...` by hand, or with a short brute force.
2. Look at the answers and guess a rule.
3. Find the reason. The usual ones are in the table below.
4. Prove both directions: why you cannot do better, and how to reach the value.
5. Compare your formula with the brute force on small inputs.

| Reason | What it looks like |
|---|---|
| Parity or a fixed sum | Each move changes a total by an even amount, or not at all |
| Steady progress | Each move lowers one quantity by at least 1, which limits the number of moves |
| Independence | Your moves never create or destroy the other player's moves |
| Pairing | Things cancel in pairs, so only the unpaired one matters |
| Symmetry | Two ants that bump and turn back look like two ants that pass through each other |

## 8. Constructive problems

A **constructive** problem asks you to build something with a property. Often many answers are correct.

Example: return `n` different integers whose sum is 0. Pairs `k` and `-k` cancel. If `n` is odd, add a single 0.

```text
n = 4:  [1, -1, 2, -2]
n = 5:  [1, -1, 2, -2, 0]
```

Because many answers are valid, test with a **checker** that verifies the property, not with one fixed output.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> zeroSum(int n) {  // n >= 1
    vector<int> result;
    for (int k = 1; k <= n / 2; k++) {
        result.push_back(k);
        result.push_back(-k);
    }
    if (n % 2 == 1) result.push_back(0);
    return result;
}

bool isValid(const vector<int>& v, int n) {
    set<int> distinct(v.begin(), v.end());
    return (int)v.size() == n && (int)distinct.size() == n
        && accumulate(v.begin(), v.end(), 0LL) == 0;
}

int main() {
    assert(isValid(zeroSum(4), 4));
    assert(zeroSum(1) == vector<int>{0});  // the smallest case
    for (int n = 1; n <= 100; n++) assert(isValid(zeroSum(n), n));
    cout << "All tests passed\n";
}
```

Ideas that often work: pair up opposites, treat odd and even `n` separately, take the smallest and largest remaining values in turn, or build the answer for `n` from the answer for `n - 2`.

## 9. Solved problems

### P1. Find Winner on a Tic Tac Toe Game ([LeetCode 1275](https://leetcode.com/problems/find-winner-on-a-tic-tac-toe-game/), Easy)

**Problem:** Players A and B take turns on an empty 3 x 3 board, and A starts. Given the valid list of moves `[row, col]`, return `"A"`, `"B"`, `"Draw"`, or `"Pending"` if the game is not over.

**Example:** `moves = [[0,0],[2,0],[1,1],[2,1],[2,2]]` gives `"A"`, because A fills the main diagonal.

**Pattern:** Simulation

**How to recognize it:** The moves are given in order, and the rules are fixed. You only replay them.

**Brute force:** Build the board and check all 8 lines after each move. It is fast enough for 3 x 3, but much slower on an n x n board.

**Key idea:** Keep one counter for each row, column and diagonal. A adds 1 and B subtracts 1. A line is full for one player exactly when its counter reaches 3 or -3.

**Dry run:** only the counters that a move touches are shown. The main diagonal has `row == col`. The other diagonal has `row + col == 2`.

| Move | Player | Cell | Row counter | Column counter | Main | Other |
|---|---|---|---|---|---|---|
| 0 | A | (0,0) | row 0: 1 | col 0: 1 | 1 | |
| 1 | B | (2,0) | row 2: -1 | col 0: 0 | | -1 |
| 2 | A | (1,1) | row 1: 1 | col 1: 1 | 2 | 0 |
| 3 | B | (2,1) | row 2: -2 | col 1: 0 | | |
| 4 | A | (2,2) | row 2: -1 | col 2: 1 | **3** | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string tictactoe(vector<vector<int>>& moves) {
        array<int, 3> rows{}, cols{};
        int mainDiagonal = 0, otherDiagonal = 0;
        for (int i = 0; i < (int)moves.size(); i++) {
            int r = moves[i][0], c = moves[i][1];
            int value = (i % 2 == 0) ? 1 : -1;  // A moves on even turns
            rows[r] += value;
            cols[c] += value;
            if (r == c) mainDiagonal += value;
            if (r + c == 2) otherDiagonal += value;
            // only lines through the new cell can have just become full
            for (int line : {rows[r], cols[c], mainDiagonal, otherDiagonal})
                if (abs(line) == 3) return i % 2 == 0 ? "A" : "B";
        }
        return moves.size() == 9 ? "Draw" : "Pending";
    }
};

string play(vector<vector<int>> moves) { return Solution().tictactoe(moves); }

int main() {
    assert(play({{0,0},{2,0},{1,1},{2,1},{2,2}}) == "A");
    assert(play({{0,0},{1,1},{0,1},{0,2},{1,0},{2,0}}) == "B");
    assert(play({{0,0},{1,1}}) == "Pending");
    // A wins with the ninth move, so a full board is not always a draw
    assert(play({{0,0},{0,1},{0,2},{1,1},{2,1},{1,0},{1,2},{2,0},{2,2}}) == "A");
    assert(play({{0,0},{1,1},{2,0},{1,0},{1,2},{2,1},{0,1},{0,2},{2,2}}) == "Draw");
    cout << "All tests passed\n";
}
```

**Complexity:** O(m) time for m moves, with constant work per move. O(1) space for 8 counters.

**Follow-up:** "Make it n x n." Use arrays of size n and `r + c == n - 1`. A line is full at n or -n, and a draw needs n * n moves. A move stays O(1).

### P2. Robot Bounded In Circle ([LeetCode 1041](https://leetcode.com/problems/robot-bounded-in-circle/), Medium)

**Problem:** A robot starts at `(0, 0)` facing north. It runs a string of `G` (step forward), `L` and `R` (turn), and repeats the string forever. Return true if it stays inside some circle.

**Example:** `"GL"` gives true: the robot walks around a small square. `"GG"` gives false.

**Pattern:** Simulation

**How to recognize it:** "Repeats forever" means you cannot simulate to the end. Something must repeat or drift away, so study **one full pass**.

**Brute force:** Run many passes and see whether the robot goes far. Without a proof, you do not know when to stop.

**Key idea:** After one pass, the robot is bounded exactly when it is back at the origin, **or** it no longer faces north.

- At the origin facing north: every pass is identical. Facing north elsewhere: every pass adds the same non-zero shift `v`, so after k passes it is at `k * v`. It escapes.
- Turned by 180 degrees: the second pass walks `-v`. The two cancel.
- Turned by 90 degrees: four passes walk `v` rotated by 0, 90, 180 and 270 degrees. These four add to zero.

**Dry run:** four passes of `"GL"`.

| Pass | Position after | Facing after |
|---|---|---|
| 1 | (0, 1) | West |
| 2 | (-1, 1) | South |
| 3 | (-1, 0) | East |
| 4 | (0, 0) | North |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isRobotBounded(string instructions) {
        const int dx[4] = {0, 1, 0, -1}, dy[4] = {1, 0, -1, 0};
        int x = 0, y = 0, d = 0;
        for (char c : instructions) {
            if (c == 'R') d = (d + 1) % 4;
            else if (c == 'L') d = (d + 3) % 4;
            else { x += dx[d]; y += dy[d]; }
        }
        return (x == 0 && y == 0) || d != 0;
    }
};

int main() {
    Solution solution;
    assert(solution.isRobotBounded("GGLLGG"));   // ends at the origin
    assert(solution.isRobotBounded("GL"));       // ends away, but turned
    assert(!solution.isRobotBounded("GG"));
    assert(solution.isRobotBounded("L"));        // never moves
    assert(!solution.isRobotBounded("GLRG"));    // turns cancel, so it drifts
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for one pass over n characters. O(1) space.

### P3. Walking Robot Simulation ([LeetCode 874](https://leetcode.com/problems/walking-robot-simulation/), Medium)

**Problem:** A robot starts at `(0, 0)` facing north. Command `-2` turns left, `-1` turns right, and `k` from 1 to 9 moves `k` unit steps. It stops before an obstacle (coordinates within 30,000) and goes on to the next command. Return the largest **squared** distance from the origin that it reaches.

**Example:** `commands = [4,-1,4,-2,4]`, `obstacles = [[2,4]]` gives `65`, at the point `(1, 8)`.

**Pattern:** Grid simulation

**How to recognize it:** A command list, turns and obstacles on a plane. At most 10^4 commands of at most 9 steps is only 90,000 steps.

**Brute force:** Scan the whole obstacle list before every step. With S steps and M obstacles that is O(S * M), about 900 million checks at the limits.

**Key idea:** Walk one step at a time, and keep the obstacles in a hash set. A point `(x, y)` becomes one number, so that it is easy to hash.

**Dry run:**

| Command | Effect | Position | Facing | Best |
|---|---|---|---|---|
| 4 | 4 steps | (0, 4) | North | 16 |
| -1 | turn right | (0, 4) | East | 16 |
| 4 | 1 step, then (2, 4) blocks | (1, 4) | East | 17 |
| -2 | turn left | (1, 4) | North | 17 |
| 4 | 4 steps | (1, 8) | North | 65 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int robotSim(vector<int>& commands, vector<vector<int>>& obstacles) {
        // |y| never passes 100,000, so a factor of 200,001 gives each point its own key
        auto key = [](int x, int y) { return x * 200001LL + y; };
        unordered_set<long long> blocked;
        for (const auto& o : obstacles) blocked.insert(key(o[0], o[1]));

        const int dx[4] = {0, 1, 0, -1}, dy[4] = {1, 0, -1, 0};
        int x = 0, y = 0, d = 0, best = 0;
        for (int command : commands) {
            if (command == -1) d = (d + 1) % 4;
            else if (command == -2) d = (d + 3) % 4;
            else {
                for (int step = 0; step < command; step++) {
                    // look before you move, so the robot never stands on an obstacle
                    if (blocked.count(key(x + dx[d], y + dy[d]))) break;
                    x += dx[d];
                    y += dy[d];
                    best = max(best, x * x + y * y);  // the answer is promised to fit in int
                }
            }
        }
        return best;
    }
};

int run(vector<int> commands, vector<vector<int>> obstacles) {
    return Solution().robotSim(commands, obstacles);
}

int main() {
    assert(run({4, -1, 3}, {}) == 25);
    assert(run({4, -1, 4, -2, 4}, {{2, 4}}) == 65);
    assert(run({5}, {{0, 1}}) == 0);                 // blocked at once
    assert(run({6, -1, -1, 6}, {{0, 0}}) == 36);     // an obstacle on the start point
    cout << "All tests passed\n";
}
```

**Complexity:** O(C * 9 + M) time on average, for C commands and M obstacles, because each step does one hash lookup. O(M) space.

**Edge cases:** an obstacle at `(0, 0)` only matters when the robot tries to come back. The best distance may happen in the middle of the path, not at the end.

### P4. Where Will the Ball Fall ([LeetCode 1706](https://leetcode.com/problems/where-will-the-ball-fall/), Medium)

**Problem:** Each cell of a grid holds a diagonal board: `1` is `\` and pushes a ball right, `-1` is `/` and pushes it left. Drop one ball into each column. Return the exit column of each ball, or `-1` if it gets stuck.

**Example:** `grid = [[1,1,-1],[-1,-1,-1]]` gives `[0,-1,-1]`.

```text
       col0 col1 col2
row 0    \    \    /
row 1    /    /    /
```

**Pattern:** Grid simulation

**How to recognize it:** A physical object moves through a grid, and each cell decides its next move. There is no choice.

**Key idea:** In each row, the ball in column `c` with board `v` wants to move to column `c + v`. It passes only if that neighbor exists and holds the **same** board. A wall stops it. A different neighbor makes a V (`\/`) that traps it.

**Dry run:** ball 0 moves to column 1 in row 0 and back to column 0 in row 1. Balls 1 and 2 are stuck in row 0, between the `\` and the `/`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findBall(vector<vector<int>>& grid) {
        int columns = (int)grid[0].size();
        vector<int> answer;
        for (int start = 0; start < columns; start++) {
            int c = start;
            for (const auto& row : grid) {
                int next = c + row[c];
                if (next < 0 || next >= columns || row[next] != row[c]) { c = -1; break; }
                c = next;
            }
            answer.push_back(c);
        }
        return answer;
    }
};

vector<int> drop(vector<vector<int>> grid) { return Solution().findBall(grid); }

int main() {
    assert((drop({{1, 1, -1}, {-1, -1, -1}}) == vector<int>{0, -1, -1}));
    assert((drop({{-1}}) == vector<int>{-1}));                  // one column: always a wall
    assert((drop({{1, 1, 1}}) == vector<int>{1, 2, -1}));       // the last ball hits the wall
    assert((drop({{1, 1}, {-1, -1}}) == vector<int>{0, -1}));   // right, then back left
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, because each of the n balls visits at most m rows. O(1) extra space, apart from the answer.

### P5. Champagne Tower ([LeetCode 799](https://leetcode.com/problems/champagne-tower/), Medium)

**Problem:** Glasses form a pyramid: row `r` (from 0) has `r + 1` glasses, each holding one cup. You pour `poured` cups into the top glass. A full glass sends its extra in equal halves to the two glasses below. How full is glass `query_glass` of row `query_row`?

**Example:** `poured = 4`, row 2, glass 1 gives `0.5`.

**Pattern:** Simulation

**How to recognize it:** Something flows by a fixed local rule. `poured` is up to 10^9, but `query_row` is below 100, so simulate **rows**, not cups.

**Brute force:** Pour one cup at a time and push each overflow down. That repeats the work 10^9 times.

**Key idea:** First store **all** the liquid that arrives at each glass, even more than 1. If the amount is above 1, pass `(amount - 1) / 2` to each child. A glass receives only from the row above, so row by row is a correct order.

**Dry run:** `poured = 4`.

| Row | Arrives | Each glass passes to each child |
|---|---|---|
| 0 | [4] | 1.5 |
| 1 | [1.5, 1.5] | 0.25, 0.25 |
| 2 | [0.25, 0.5, 0.25] | nothing |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    double champagneTower(int poured, int query_row, int query_glass) {
        vector<double> row = {(double)poured};
        for (int r = 0; r < query_row; r++) {
            vector<double> below(r + 2, 0.0);
            for (int g = 0; g <= r; g++) {
                double share = max(0.0, row[g] - 1.0) / 2.0;
                below[g] += share;
                below[g + 1] += share;
            }
            row = below;
        }
        return min(1.0, row[query_glass]);  // a glass keeps at most one cup
    }
};

bool close(double a, double b) { return fabs(a - b) < 1e-9; }

int main() {
    Solution s;
    assert(close(s.champagneTower(4, 2, 1), 0.5));
    assert(close(s.champagneTower(4, 2, 0), 0.25));
    assert(close(s.champagneTower(0, 0, 0), 0.0));               // nothing poured
    assert(close(s.champagneTower(1, 1, 1), 0.0));               // the top keeps it all
    assert(close(s.champagneTower(100000009, 33, 17), 1.0));
    cout << "All tests passed\n";
}
```

**Complexity:** O(R^2) time for `R = query_row`, because the rows have 1, 2, ... R glasses. O(R) space, because only one row and the next are kept.

### P6. Walking Robot Simulation II ([LeetCode 2069](https://leetcode.com/problems/walking-robot-simulation-ii/), Medium)

**Problem:** A robot starts at `(0, 0)` of a `width x height` grid (sides at least 2), facing East. For each step, if the next cell is outside, it first turns counterclockwise and then moves. Design `step(num)`, `getPos()` and `getDir()`.

**Example:** on a 6 x 3 grid, `step(2)`, `step(2)` ends at `[4,0]` facing `East`. Then `step(2)`, `step(1)`, `step(4)` ends at `[1,2]` facing `West`.

**Pattern:** Simulation

**How to recognize it:** `num` can be 10^5 on each of up to 10^4 calls, and the robot only goes round the **border**. A path that closes on itself is a cycle.

**Brute force:** Move cell by cell: up to 10^9 moves in total.

**Key idea:** The loop has `2 * (width - 1) + 2 * (height - 1)` cells. Store only the distance `p` along the loop, modulo that length. Compute the position and direction from `p`. One special case: at `p = 0` the robot faces East if it never moved, and South if it came back.

**Dry run:** `width = 6`, `height = 3`, loop length 14. Bottom edge: p up to 5. Right edge: up to 7. Top edge: up to 12. Left edge: the rest.

| Call | p | Edge | Position | Facing |
|---|---|---|---|---|
| step(2) | 2 | bottom | (2, 0) | East |
| step(2) | 4 | bottom | (4, 0) | East |
| step(2) | 6 | right | (5, 1) | North |
| step(1) | 7 | right | (5, 2) | North |
| step(4) | 11 | top | (1, 2) | West |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Robot {
    int w, h, length, p = 0;
    bool moved = false;

    pair<vector<int>, string> locate() const {
        // "<=": at a corner the robot has not turned yet
        if (p == 0 && moved) return {{0, 0}, "South"};
        if (p <= w - 1) return {{p, 0}, "East"};
        if (p <= w - 1 + h - 1) return {{w - 1, p - (w - 1)}, "North"};
        if (p <= 2 * (w - 1) + h - 1) return {{w - 1 - (p - (w - 1) - (h - 1)), h - 1}, "West"};
        return {{0, length - p}, "South"};
    }

public:
    Robot(int width, int height) : w(width), h(height), length(2 * (width - 1) + 2 * (height - 1)) {}
    void step(int num) {
        p = (p + num) % length;
        moved = true;
    }
    vector<int> getPos() { return locate().first; }
    string getDir() { return locate().second; }
};

int main() {
    Robot robot(6, 3);
    robot.step(2);
    robot.step(2);
    assert((robot.getPos() == vector<int>{4, 0}) && robot.getDir() == "East");
    robot.step(2);
    robot.step(1);
    robot.step(4);
    assert((robot.getPos() == vector<int>{1, 2}) && robot.getDir() == "West");

    Robot tiny(2, 2);
    assert(tiny.getDir() == "East");  // never moved
    tiny.step(4);                     // one full loop
    assert((tiny.getPos() == vector<int>{0, 0}) && tiny.getDir() == "South");

    Robot big(6, 3);
    big.step(100000);                 // 100000 % 14 is 12
    assert((big.getPos() == vector<int>{0, 2}) && big.getDir() == "West");
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time for every call, because it is only arithmetic. O(1) space.

### P7. Maximum Profit of Operating a Centennial Wheel ([LeetCode 1599](https://leetcode.com/problems/maximum-profit-of-operating-a-centennial-wheel/), Medium)

**Problem:** Before rotation `i`, `customers[i]` people arrive. At each rotation at most 4 waiting people board, each paying `boardingCost`, and the rotation costs `runningCost`. You may stop at any time. Return the fewest rotations that give the largest profit, or `-1` if the profit is never positive.

**Example:** `customers = [8,3]`, `boardingCost = 5`, `runningCost = 6` gives `3`.

**Pattern:** Simulation

**How to recognize it:** The rules fix what each rotation does. Your only choice is when to stop, so record the profit after every rotation.

**Key idea:** Keep one number, the people waiting. Continue while customers will still arrive **or** someone waits. Update the answer only when the profit is **strictly** higher, so ties keep the smaller count.

**Dry run:**

| Rotation | Arrive | Board | Still waiting | Profit | Answer |
|---|---|---|---|---|---|
| 1 | 8 | 4 | 4 | 20 - 6 = 14 | 1 |
| 2 | 3 | 4 | 3 | 14 + 14 = 28 | 2 |
| 3 | 0 | 3 | 0 | 28 + 9 = 37 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minOperationsMaxProfit(vector<int>& customers, int boardingCost, int runningCost) {
        long long waiting = 0, profit = 0, best = 0;
        int answer = -1, n = (int)customers.size();
        for (int i = 0; i < n || waiting > 0; i++) {
            if (i < n) waiting += customers[i];
            long long board = min(4LL, waiting);
            waiting -= board;
            profit += board * boardingCost - runningCost;
            if (profit > best) {
                best = profit;
                answer = i + 1;
            }
        }
        return answer;
    }
};

int run(vector<int> customers, int boarding, int running) {
    return Solution().minOperationsMaxProfit(customers, boarding, running);
}

int main() {
    assert(run({8, 3}, 5, 6) == 3);
    assert(run({10, 9, 6}, 6, 4) == 7);
    assert(run({3, 4, 0, 5, 1}, 1, 92) == -1);
    assert(run({0}, 1, 1) == -1);       // nobody comes
    assert(run({4, 1}, 5, 5) == 1);     // profit 15 twice: keep the first
    assert(run({0, 8}, 10, 1) == 3);    // an empty rotation still happens
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + C / 4) time, where C is the total number of customers. Each customer count is at most 50, so this is O(n). O(1) space.

**Follow-up:** "What if one arrival can be 10^9 people?" After the last arrival, all full rotations earn the same amount. Compute them with one division.

### P8. Remove Colored Pieces if Both Neighbors are the Same Color ([LeetCode 2038](https://leetcode.com/problems/remove-colored-pieces-if-both-neighbors-are-the-same-color/), Medium)

**Problem:** A line of `A` and `B` pieces. Alice moves first and removes an `A` whose two neighbors are both `A`. Bob does the same with `B`. A player with no move loses. With best play, does Alice win?

**Example:** `"AAABABB"` gives true: Alice removes one `A`, and Bob has no move.

**Pattern:** Invariants and parity

**How to recognize it:** A turn game, but ask first whether one player's move can change the other player's options.

**Brute force:** Search the whole game tree. It grows exponentially.

**Key idea:** Removing the middle of `AAA` leaves two `A` next to each other. No groups of `B` merge or split. A run of `L >= 3` equal letters gives exactly `L - 2` moves, in any order. So count the triples `AAA` (call it `a`) and `BBB` (call it `b`). If `a > b`, Bob runs out first. If `a <= b`, Alice runs out first, because she starts. So Alice wins exactly when `a > b`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool winnerOfGame(string colors) {
        int a = 0, b = 0;
        for (int i = 1; i + 1 < (int)colors.size(); i++) {
            if (colors[i - 1] != colors[i] || colors[i] != colors[i + 1]) continue;
            if (colors[i] == 'A') a++;
            else b++;
        }
        return a > b;
    }
};

int main() {
    Solution s;
    assert(s.winnerOfGame("AAABABB"));
    assert(!s.winnerOfGame("AA"));
    assert(!s.winnerOfGame("A"));
    assert(!s.winnerOfGame("ABBBBBBBAAA"));  // 1 move against 5
    assert(!s.winnerOfGame("AAAABBBB"));     // 2 against 2: the starter loses
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for one pass. O(1) space.

### P9. Bulb Switcher ([LeetCode 319](https://leetcode.com/problems/bulb-switcher/), Medium)

**Problem:** `n` bulbs are off. In round `i`, for `i` from 1 to `n`, you toggle every `i`-th bulb. How many bulbs are on at the end?

**Example:** `n = 6` gives `2`: bulbs 1 and 4.

**Pattern:** Invariants and parity

**How to recognize it:** One number up to 10^9 goes in, one number comes out, and the process only toggles. Only the parity of each bulb's toggle count matters.

**Brute force:** Simulate all rounds. That is O(n log n) time and O(n) memory, too much for 10^9.

**Key idea:** Bulb `k` is toggled once for each divisor of `k`. Divisors come in pairs `(d, k / d)`, so the count is even. The exception is a perfect square, where one pair is a single number. So only the squares stay on, and there are `floor(sqrt(n))` of them.

**Dry run:**

| Bulb | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Toggled in rounds | 1 | 1, 2 | 1, 3 | 1, 2, 4 | 1, 5 | 1, 2, 3, 6 |
| Final | **on** | off | off | **on** | off | off |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int bulbSwitch(int n) {
        long long root = (long long)sqrt((double)n);
        while (root * root > n) root--;               // guard against rounding
        while ((root + 1) * (root + 1) <= n) root++;
        return (int)root;
    }
};

int main() {
    Solution s;
    assert(s.bulbSwitch(6) == 2);
    assert(s.bulbSwitch(0) == 0);
    assert(s.bulbSwitch(1000000000) == 31622);  // 31623 squared is too big
    for (int n = 0; n <= 200; n++) {            // check the formula by simulation
        vector<int> on(n + 1, 0);
        for (int step = 1; step <= n; step++)
            for (int k = step; k <= n; k += step) on[k] ^= 1;
        assert(s.bulbSwitch(n) == accumulate(on.begin(), on.end(), 0));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space, taking `sqrt` as one operation.

### P10. Moving Stones Until Consecutive ([LeetCode 1033](https://leetcode.com/problems/moving-stones-until-consecutive/), Medium)

**Problem:** Three stones lie at different integer positions. A move takes an end stone and puts it on a free position strictly between the two end stones. The game ends when the three positions are consecutive. Return `[fewest moves, most moves]`.

**Example:** positions `1, 2, 5` give `[1, 2]`: jump 5 to 3, or go 5 to 4 to 3.

**Pattern:** Constructive

**How to recognize it:** Only three objects, and you are asked for a minimum and a maximum. The answer comes from a few cases.

**Key idea:** Sort to `x < y < z`. The free cells are `left = y - x - 1` and `right = z - y - 1`.

- **Maximum is `left + right`.** Each move shrinks `z - x` by at least 1, from its start down to 2. You reach this by always stepping an end stone 1 closer.
- **Minimum is 0** when both gaps are 0.
- **Minimum is 1** when a gap is 0 or 1. Move the far stone next to the close pair, or into the one-cell hole.
- **Minimum is 2** otherwise. One move leaves two old stones at least 3 apart, so it cannot finish. Two moves can: put `x` at `y + 1`, then `z` at `y + 2`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> numMovesStones(int a, int b, int c) {
        int p[3] = {a, b, c};
        sort(p, p + 3);
        int left = p[1] - p[0] - 1, right = p[2] - p[1] - 1;
        int fewest = 2;
        if (left == 0 && right == 0) fewest = 0;
        else if (left <= 1 || right <= 1) fewest = 1;
        return {fewest, left + right};
    }
};

int main() {
    Solution s;
    assert((s.numMovesStones(1, 2, 5) == vector<int>{1, 2}));
    assert((s.numMovesStones(4, 3, 2) == vector<int>{0, 0}));   // already done, unsorted
    assert((s.numMovesStones(3, 5, 1) == vector<int>{1, 2}));   // two holes of size 1
    assert((s.numMovesStones(1, 10, 20) == vector<int>{2, 17}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space.

### P11. Prison Cells After N Days ([LeetCode 957](https://leetcode.com/problems/prison-cells-after-n-days/), Medium)

**Problem:** Eight cells in a row are 0 or 1. Each day, a cell becomes 1 if its two neighbors were equal, otherwise 0. The two end cells have only one neighbor, so they become 0. Return the cells after `n` days, with `n` up to 10^9.

**Example:** `[1,0,0,1,0,0,1,0]`, `n = 10^9` gives `[0,0,1,1,1,1,1,0]`.

**Pattern:** Cycle detection

**How to recognize it:** A fixed rule, a **tiny** state (8 bits, so at most 256 states) and a **huge** number of steps.

**Brute force:** O(n) days: 10^9 rounds of work.

**Key idea:** Store the state as 8 bits and use the method of section 4. For all cells at once, `(s << 1) ^ (s >> 1)` marks where the neighbors differ. Flip it, and keep bits 1 to 6 with the mask `0x7E`. See [bit manipulation](../05-core-patterns/17-bit-manipulation.md).

**Dry run:** cell 0 is written first.

```text
day 0   10010010
day 1   00010010
day 2   01010010
...
day 6   00111110
...
day 15  00010010   same as day 1: start 1, length 14
10^9:   1 + (10^9 - 1) % 14 = 6, so the answer is day 6
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> prisonAfterNDays(vector<int>& cells, int n) {
        int state = 0;
        for (int i = 0; i < 8; i++) state |= cells[i] << i;
        vector<int> firstDay(256, -1), history;
        for (int day = 0; day < n; day++) {
            if (firstDay[state] != -1) {
                int start = firstDay[state], length = day - start;
                state = history[start + (n - start) % length];
                break;
            }
            firstDay[state] = day;
            history.push_back(state);
            state = ~((state << 1) ^ (state >> 1)) & 0x7E;  // all cells change together
        }
        vector<int> result(8);
        for (int i = 0; i < 8; i++) result[i] = (state >> i) & 1;
        return result;
    }
};

vector<int> after(vector<int> cells, int n) { return Solution().prisonAfterNDays(cells, n); }

int main() {
    vector<int> a = {0, 1, 0, 1, 1, 0, 0, 1}, b = {1, 0, 0, 1, 0, 0, 1, 0};
    assert((after(a, 7) == vector<int>{0, 0, 1, 1, 0, 0, 0, 0}));
    assert((after(b, 1000000000) == vector<int>{0, 0, 1, 1, 1, 1, 1, 0}));
    assert(after(b, 0) == b);              // no days pass
    assert(after(b, 15) == after(b, 1));   // one full cycle later
    for (int n = 1; n <= 40; n++) assert(after(a, n) == after(after(a, n - 1), 1));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space. After day 0 both ends are 0, so only 64 states remain and one soon repeats.

**Edge cases:** the ends of day 0 may be 1, but later ends are always 0. So day 0 may never return. Do not assume that the cycle starts at day 0.

### P12. Candy Crush ([LeetCode 723](https://leetcode.com/problems/candy-crush/), Medium, Premium)

**Problem:** In a grid of candy types (0 means empty), every horizontal or vertical run of 3 or more equal candies is crushed, all at the same moment. Candies above then fall down. Repeat until nothing can be crushed, and return the board.

**Example:** two rounds happen here.

```text
start      after round 1    after round 2
4 2 6      0 0 0            0 0 0
4 3 7      4 2 6            0 2 6
1 1 1      4 3 7            0 3 7
4 5 8      4 5 8            0 5 8
```

**Pattern:** Grid simulation

**How to recognize it:** "All at the same time" and "repeat until stable" describe a loop of rounds. Nothing is chosen.

**Key idea:** Each round has two phases. **Mark** every run of three by making its values negative, and compare with `abs`, so a candy can belong to a row run and a column run. Then apply **gravity** to each column: a write position starts at the bottom, collects the positive values, and fills the rest with 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> candyCrush(vector<vector<int>>& board) {
        int m = (int)board.size(), n = (int)board[0].size();
        while (true) {
            bool found = false;
            for (int r = 0; r < m; r++) {
                for (int c = 0; c < n; c++) {
                    int v = abs(board[r][c]);
                    if (v == 0) continue;  // empty cells never form a run
                    if (c + 2 < n && abs(board[r][c + 1]) == v && abs(board[r][c + 2]) == v) {
                        board[r][c] = board[r][c + 1] = board[r][c + 2] = -v;
                        found = true;
                    }
                    if (r + 2 < m && abs(board[r + 1][c]) == v && abs(board[r + 2][c]) == v) {
                        board[r][c] = board[r + 1][c] = board[r + 2][c] = -v;
                        found = true;
                    }
                }
            }
            if (!found) return board;
            for (int c = 0; c < n; c++) {
                int write = m - 1;
                for (int r = m - 1; r >= 0; r--)
                    if (board[r][c] > 0) board[write--][c] = board[r][c];
                while (write >= 0) board[write--][c] = 0;
            }
        }
    }
};

using Board = vector<vector<int>>;
Board crush(Board board) { return Solution().candyCrush(board); }

int main() {
    assert((crush({{4, 2, 6}, {4, 3, 7}, {1, 1, 1}, {4, 5, 8}})
            == Board{{0, 0, 0}, {0, 2, 6}, {0, 3, 7}, {0, 5, 8}}));
    assert((crush({{1, 2}, {2, 1}}) == Board{{1, 2}, {2, 1}}));  // already stable
    // one corner candy belongs to a row run and a column run
    assert((crush({{1, 1, 1}, {1, 2, 3}, {1, 4, 5}}) == Board{{0, 0, 0}, {0, 2, 3}, {0, 4, 5}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O((m * n)^2) time. One round costs O(m * n), and every round except the last removes at least 3 candies. O(1) extra space.

### P13. Count Triplets: geometric progression with ratio r (Classic, Medium)

**Problem:** Given up to 10^5 integers from 1 to 10^9, and a ratio `r` from 1 to 10^9, count the index triples `i < j < k` with `nums[j] = nums[i] * r` and `nums[k] = nums[j] * r`.

**Example:** `nums = [1,3,9,9,27,81]`, `r = 3` gives `6`: two triples each of `(1,3,9)`, `(3,9,27)` and `(9,27,81)`.

**Pattern:** Enumeration

**How to recognize it:** "Count triplets", in index order, where the middle value fixes both others.

**Brute force:** Three loops, O(n^3).

**Key idea:** Fix the middle. It needs `middle / r` on its left and `middle * r` on its right. Keep one hash map of counts for each side, and multiply.

**Dry run:**

| Middle | Left count of middle / r | Right count of middle * r | Added | Total |
|---|---|---|---|---|
| 1 | 1 is not divisible by 3 | | 0 | 0 |
| 3 | one 1 | two 9s | 2 | 2 |
| 9 (first) | one 3 | one 27 | 1 | 3 |
| 9 (second) | one 3 | one 27 | 1 | 4 |
| 27 | two 9s | one 81 | 2 | 6 |
| 81 | one 27 | no 243 | 0 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long countTriplets(const vector<long long>& nums, long long r) {
    unordered_map<long long, long long> left, right;
    for (long long x : nums) right[x]++;
    long long total = 0;
    for (long long middle : nums) {
        right[middle]--;  // now right holds only positions after the middle
        if (middle % r == 0) total += left[middle / r] * right[middle * r];
        left[middle]++;   // added last, so the middle never pairs with itself
    }
    return total;
}

int main() {
    assert(countTriplets({1, 3, 9, 9, 27, 81}, 3) == 6);
    assert(countTriplets({}, 2) == 0);
    assert(countTriplets({9, 3, 1}, 3) == 0);     // right values, wrong order
    assert(countTriplets({5, 5, 5, 5}, 1) == 4);  // r = 1: choose any 3 of 4
    assert(countTriplets(vector<long long>(100000, 7), 1) == 166661666700000LL);  // needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, with a fixed number of hash operations per item. O(n) space for the two maps.

**Follow-up:** "What if the indexes may be in any order?" For `r > 1`, multiply the counts of `v`, `v * r` and `v * r * r`, and add over all `v`. Skip `v` if `v * r > 10^9`: `v * r * r` could overflow. For `r = 1`, use "choose 3".

### P14. Robot Collisions ([LeetCode 2751](https://leetcode.com/problems/robot-collisions/), Hard)

**Problem:** Up to 10^5 robots at different positions on a line move left (`L`) or right (`R`), starting together at the same speed. When two meet, the one with less health is removed. The other loses 1 health and goes on. Equal healths remove both. Return the healths of the survivors **in input order**. The input is not sorted, and positions and healths are from 1 to 10^9.

**Example:** `positions = [9,4,1,6,2]`, `healths = [7,3,2,5,6]`, `directions = "LRLLR"` gives `[6,2]`: the survivors started at positions 9 and 1. Sorted by position, the robots are:

```text
position    1   2   4   6   9
direction   L   R   R   L   L
health      2   6   3   5   7
```

**Pattern:** Stack simulation

**How to recognize it:** Every collision follows a fixed rule, so you simulate. But positions reach 10^9, so do not move a clock second by second. Two robots can meet only if the left one moves `R` and the right one moves `L`. An `L` robot meets the **nearest** surviving `R` robot on its left first. "Nearest first" means "last added, first used": a stack. This builds on the state modeling of section 2. It is a harder form of Asteroid Collision in [Stack from zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md): here you must sort first, and the winner gets weaker.

**Brute force:** Sort by position. Find two neighbors where the left one moves `R` and the right one moves `L`. No other robot can reach either of them first, so let them fight. Search again until no such pair exists. There are fewer than n fights, but each search is O(n). The total is O(n^2), too slow for 10^5 robots.

**Key idea:** Visit the robots from left to right by **position**. Keep a stack of the surviving `R` robots. The top is the nearest one.

- An `R` robot goes onto the stack. It waits for an `L` robot from further right.
- An `L` robot fights the top again and again, until it is removed or the stack is empty. If the stack empties, it survives for good.
- A robot further right cannot interfere. If it moves `R`, it goes away. If it moves `L`, it stays behind the current one.
- `L` robots further left were handled earlier. This matches real time, because they are ahead and reach the waiting robots first.

Sort the **indexes**, not the data. A health of 0 marks a removed robot, and the survivors are then read in input order.

**Dry run:** the stack is written as `position(health)`, with the top on the right.

| Robot at | Moves, health | What happens | Stack after |
|---|---|---|---|
| 1 | L, 2 | no `R` robot waits: it survives | empty |
| 2 | R, 6 | push | 2(6) |
| 4 | R, 3 | push | 2(6), 4(3) |
| 6 | L, 5 | removes 4(3) and drops to 4 | 2(6) |
| 6 | L, 4 | is removed by 2(6), which drops to 5 | 2(5) |
| 9 | L, 7 | removes 2(5) and drops to 6 | empty |

In input order (positions 9, 4, 1, 6, 2) the healths are now 6, 0, 2, 0, 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> survivedRobotsHealths(vector<int>& positions, vector<int>& healths, string directions) {
        vector<int> order(positions.size());
        iota(order.begin(), order.end(), 0);
        // sort indexes, so that healths stays in input order
        sort(order.begin(), order.end(), [&](int a, int b) { return positions[a] < positions[b]; });

        vector<int> waiting;  // stack of R robots; the back is the nearest one
        for (int i : order) {
            if (directions[i] == 'R') {
                waiting.push_back(i);
                continue;
            }
            while (healths[i] > 0 && !waiting.empty()) {
                int top = waiting.back();
                if (healths[top] > healths[i]) {
                    healths[top]--;
                    healths[i] = 0;
                } else if (healths[top] < healths[i]) {
                    healths[top] = 0;
                    healths[i]--;
                    waiting.pop_back();
                } else {
                    healths[top] = healths[i] = 0;
                    waiting.pop_back();
                }
            }
        }
        vector<int> survivors;
        for (int health : healths)
            if (health > 0) survivors.push_back(health);
        return survivors;
    }
};

vector<int> fight(vector<int> positions, vector<int> healths, string directions) {
    return Solution().survivedRobotsHealths(positions, healths, directions);
}

int main() {
    assert((fight({9, 4, 1, 6, 2}, {7, 3, 2, 5, 6}, "LRLLR") == vector<int>{6, 2}));
    assert((fight({3, 5, 2, 6}, {10, 10, 15, 12}, "RLRL") == vector<int>{14}));
    assert((fight({7}, {1}, "L") == vector<int>{1}));                   // one robot
    assert((fight({1, 2}, {4, 4}, "LR") == vector<int>{4, 4}));         // moving apart
    assert(fight({2, 1}, {4, 4}, "LR").empty());                        // unsorted, and they meet
    assert((fight({1, 2, 3, 4}, {1, 1, 1, 4}, "RRRL") == vector<int>{1}));  // wins three fights
    assert((fight({1, 2, 3}, {3, 1, 1}, "RLL") == vector<int>{1}));     // the top survives twice
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. All fights together cost O(n), because each turn of the `while` loop pops a robot from the stack or removes the current one. O(n) space for the order, the stack and the answer.

**Edge cases:** unsorted positions. The answer follows input order, not position order. An `L` robot never meets an `R` robot on its right. A winner never reaches 0, because it was strictly stronger.

**Follow-up:** "The winner now loses as much health as the loser had." Only the fight branches change. The sort and the stack stay, because who can meet whom is the same.

### P15. Super Palindromes ([LeetCode 906](https://leetcode.com/problems/super-palindromes/), Hard)

**Problem:** A **palindrome** reads the same in both directions. A **super-palindrome** is a palindrome that is also the square of a palindrome. Given the strings `left` and `right`, with `1 <= left <= right < 10^18` as numbers, count the super-palindromes from `left` to `right`, both included.

**Example:** `left = "4"`, `right = "1000"` gives `4`: the numbers 4, 9, 121 and 484. The palindrome 676 does not count, because its square root 26 is not a palindrome.

**Pattern:** Enumeration

**How to recognize it:** You count special numbers in a huge range, up to 10^18. Each one comes from a much smaller number: its square root. That root is a palindrome, so its first half already fixes it. This is section 5 taken two steps further: loop over the **smallest thing that builds a candidate**.

**Brute force:** Test every number in the range: up to about 10^18 of them. Looping over every square root is better, but that is still up to about 10^9 roots with digit checks. Both are too slow.

**Key idea:** Shrink the loop twice.

1. `x = root * root` is below 10^18, so `root` is below 10^9.
2. `root` is a palindrome, so build it from its first half. The half `12` gives `121` (odd length, `2` is the middle) and `1221` (even length). A root has at most 9 digits, so its half has at most 5: halves from 1 to 99,999 are enough.

Each palindrome has one length and one first half, so each root is built exactly once. Square it, then check the range and the palindrome property.

Skip a root of 10^9 or more **before** squaring. An even-length root can have 10 digits, and its square may not fit in `long long`.

**Dry run:** `left = "4"`, `right = "1000"`.

| Half | Odd-length root: square | Even-length root: square | Count so far |
|---|---|---|---|
| 1 | 1: 1, below `left` | 11: 121, yes | 1 |
| 2 | 2: 4, yes | 22: 484, yes | 3 |
| 3 | 3: 9, yes | 33: 1089, above `right` | 4 |
| 4 to 9 | 16 to 81, no palindrome | above `right` | 4 |
| 10 and more | above `right` | above `right` | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static long long mirror(long long half, bool oddLength) {
        long long result = half;
        // for an odd length, the last digit of half is the middle: do not repeat it
        for (long long rest = oddLength ? half / 10 : half; rest > 0; rest /= 10)
            result = result * 10 + rest % 10;
        return result;
    }

    static bool isPalindrome(long long x) {
        string s = to_string(x);
        return equal(s.begin(), s.end(), s.rbegin());
    }

public:
    int superpalindromesInRange(string left, string right) {
        long long low = stoll(left), high = stoll(right);
        int count = 0;
        for (long long half = 1; half < 100000; half++) {
            for (bool oddLength : {true, false}) {
                long long root = mirror(half, oddLength);
                if (root >= 1000000000) continue;  // the square would be at least 10^18
                long long square = root * root;
                if (square >= low && square <= high && isPalindrome(square)) count++;
            }
        }
        return count;
    }
};

int main() {
    Solution s;
    assert(s.superpalindromesInRange("4", "1000") == 4);
    assert(s.superpalindromesInRange("1", "2") == 1);        // only 1
    assert(s.superpalindromesInRange("121", "121") == 1);    // both ends count
    assert(s.superpalindromesInRange("676", "676") == 0);    // the root 26 is no palindrome
    // 111111111 squared: a root with 9 digits
    assert(s.superpalindromesInRange("12345678987654321", "12345678987654321") == 1);
    assert(s.superpalindromesInRange("999999999999999999", "999999999999999999") == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** For these limits the loop is fixed: 99,999 halves, two roots each, and a few dozen digit steps per root. For a general upper limit M, only O(M^(1/4)) halves are needed, so a loop that stops there takes O(M^(1/4) log M) time. O(log M) space for the digit string.

**Edge cases:** 1 is a super-palindrome. Both ends of the range count. Read the limits with `stoll`, because `int` is too small and `double` loses digits.

**Follow-up:** "There are many queries." Build all super-palindromes once and sort them. Each query is then two binary searches: `upper_bound(high) - lower_bound(low)`.

## Common pitfalls

1. **Coding before reading all the rules.** Order matters: arrive then board, or board then arrive? Trace the given example by hand first.
2. **`d = (d - 1) % 4` for a left turn.** It gives `-1` in C++. Use `(d + 3) % 4`.
3. **Updating in place when changes are simultaneous.** Later cells read new values. Copy the old state, or mark first.
4. **A cycle that does not start at step 0.** `state[n % length]` is wrong when there is a tail. Use `start + (n - start) % length`.
5. **An incomplete state.** A robot at an old position may still act differently now. Put the direction and the place in the command string into the state too.
6. **Multiplying counts in `int`.** `leftCount * rightCount` and the total can pass 2 billion. Use `long long`.
7. **Guessing a brainteaser formula from one or two examples.** Compare it with a brute force for all small inputs.

## Practice list

- [ ] [Robot Return to Origin](https://leetcode.com/problems/robot-return-to-origin/) (LeetCode 657, Easy): add up the moves.
- [ ] [Find N Unique Integers Sum up to Zero](https://leetcode.com/problems/find-n-unique-integers-sum-up-to-zero/) (LeetCode 1304, Easy): pairs of opposites.
- [ ] [Happy Number](https://leetcode.com/problems/happy-number/) (LeetCode 202, Easy): detect the repeating number.
- [ ] [Minimum Cost to Move Chips to The Same Position](https://leetcode.com/problems/minimum-cost-to-move-chips-to-the-same-position/) (LeetCode 1217, Easy): only the parity of a position matters.
- [ ] [Spiral Matrix III](https://leetcode.com/problems/spiral-matrix-iii/) (LeetCode 885, Medium): side lengths grow 1, 1, 2, 2, 3, 3.
- [ ] [Last Moment Before All Ants Fall Out of a Plank](https://leetcode.com/problems/last-moment-before-all-ants-fall-out-of-a-plank/) (LeetCode 1503, Medium): ants that bump can be seen as passing through.
- [ ] [Count Number of Teams](https://leetcode.com/problems/count-number-of-teams/) (LeetCode 1395, Medium): fix the middle soldier.
- [ ] [Beautiful Arrangement II](https://leetcode.com/problems/beautiful-arrangement-ii/) (LeetCode 667, Medium): alternate the smallest and largest values.
- [ ] [Transform to Chessboard](https://leetcode.com/problems/transform-to-chessboard/) (LeetCode 782, Hard): find what row and column swaps cannot change.
- [ ] [Poor Pigs](https://leetcode.com/problems/poor-pigs/) (LeetCode 458, Hard): count how many outcomes one pig can show.

## Interview questions

<details>
<summary><strong>Q1. When can you skip ahead in a simulation?</strong></summary>

When the next state depends only on the current one, and there are finitely many states. Some state must then repeat. I store when I first saw each state and jump with the cycle length.

</details>

<details>
<summary><strong>Q2. How do you make an O(n^3) enumeration faster?</strong></summary>

I look for an unknown that the others determine, and compute it or look it up in a hash map. For ordered triples whose two sides depend only on the middle, I fix it and count each side. Sorting plus two pointers, or prefix information, can also remove a loop.

</details>

<details>
<summary><strong>Q3. What is an invariant, and what can it prove?</strong></summary>

It is a property that no allowed move changes, such as the parity of a sum. If the target has a different value of that property, the target is unreachable. It does not prove the opposite: a matching value may still be unreachable, so I need a construction for that direction.

</details>

<details>
<summary><strong>Q4. The interviewer gives you a brainteaser and you see nothing. What do you do?</strong></summary>

I work out `n = 1` to about 6 aloud and look for a pattern. Then I ask what each move changes and what it cannot change.

</details>
