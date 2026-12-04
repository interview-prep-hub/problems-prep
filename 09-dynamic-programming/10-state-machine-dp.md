# State Machine DP

> **Level:** Intermediate · **Priority:** T1 · **Time:** 270 min · **Read first:** [Dynamic programming from zero](01-dp-from-zero.md), [1D dynamic programming](02-one-dimensional-dp.md) · **Next:** [Tree DP](11-tree-dp.md)

In state machine DP, you walk through the input once, and at every moment you are in one of a few named situations, such as "holding a share" or "last house painted red". You keep the best answer for each situation. This one idea solves the whole stock trading family, the painting problems and many "count the strings" questions.

## Quick revision

- A **state** is a short fact about the past that changes what you may do next.
- A **transition** is a legal move from one state to another in one step. Draw states as circles and transitions as arrows.
- For each state, `new value = best over all incoming arrows of (old value of the source + gain of the arrow)`.
- Keeping one value per state is safe because two histories that end in the same state have the same future moves, with the same gains.
- **Maximum:** impossible states start very negative. **Minimum:** very large. **Counting:** zero.
- The state where you really start gets 0 (or count 1).
- Compute new values from the **previous step's** values. Update in place only if you can prove it changes nothing.
- Stock, unlimited trades: two states, `free` and `hold`.
- **Fee:** subtract it on one arrow only. **Cooldown:** add a third state, `sold`.
- **At most k trades:** the state also holds the number of trades used. O(nk) time, O(k) space.
- **Painting:** the state is the color of the last item. With k colors, keep the smallest and second smallest totals to get O(nk) instead of O(nk^2).
- **Counting strings with rules:** the state is the part of the string's end that can still matter. Add instead of taking the max. Each string must follow exactly one path.
- Two independent rules: the state is a pair, and the number of states multiplies.
- Cost is O(n * number of arrows) time. Space is O(number of states), unless you must rebuild the choices.

## How to recognize it

Ask these four questions. If all four answers are yes, build a state machine.

1. Do you process the input **in order**, making one choice at each step (a day, a house, a character)?
2. Does a **small fact about the past** decide which choices are legal now, or what they earn?
3. Can you **list every value** of that fact, and is the list small (a few values, or a few times k)?
4. Does the question ask for a **maximum**, a **minimum**, **yes or no**, or a **number of ways**?

| Words in the problem | What they tell you |
|---|---|
| "buy and sell", "hold at most one share" | States `free` and `hold` |
| "transaction fee" | Subtract the fee on the sell arrow (or the buy arrow, not both) |
| "cooldown", "cannot buy the next day" | One extra state for "just sold" |
| "at most two transactions", "at most k transactions" | The state includes how many trades are used |
| "`costs[i][j]` is the cost of painting house i with color j" | One state per color |
| "no two adjacent ... the same" | The state is the choice made on the previous item |
| "alternating sum", "even positions minus odd positions" in a subsequence | The state is whether you have picked an even or odd number of items |
| "never 3 or more in a row" | The state is the length of the current run: 0, 1 or 2 |
| "at most one absence", "may use this once" | The state is how much of the allowance is used |
| "switching costs extra", "may change lane" | The state is the mode or lane you are in |
| "how many strings of length n", with a rule about neighbors, "modulo 10^9 + 7" | A counting machine |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Only **one** buy and one sell | [Keep the lowest price so far](../02-arrays-strings-hashing/01-arrays-from-zero.md) | A machine works, but one running minimum is simpler. |
| Unlimited trades, no fee, no cooldown | [Greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) | Adding every rise is enough. The machine also works. |
| Largest sum of a contiguous piece | [Kadane's algorithm](../05-core-patterns/08-kadane-and-subarray-dp.md) | It is a tiny machine with a known template. |
| The past matters as a **total**, such as weight used up to W | [0/1 knapsack](04-zero-one-knapsack.md) or [unbounded knapsack](05-unbounded-knapsack.md) | The state is a number as large as W, not a few named situations. |
| The past matters as **which items** were used | [Bitmask DP](12-bitmask-dp.md) | The state is a whole set. There are 2^n of them. |
| The next pick must be **larger than the last pick** | [Longest increasing subsequence](06-longest-increasing-subsequence.md) | The state is the last value or index, so there are up to n states. |
| The answer for a piece depends on how you **split** it | [Interval DP](09-interval-dp.md) | One left to right pass cannot express a split. |
| The same machine, but n is about 10^18 | [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md) | You cannot loop n times. |
| "does not contain this long word" | [Finite automata](../10-string-algorithms/08-finite-automata-and-regex.md) | It is still a machine, but you build its arrows with string matching. |
| Count numbers up to N with a digit rule | [Digit DP](13-digit-dp.md) | You also need to remember whether you are still at the upper limit. |

## 1. The idea in plain English

Think of a turnstile at a metro station. It is either **locked** or **open**. A ticket moves it from locked to open. A person walking through moves it back. To know what can happen next, you only need to know which of the two it is in now. You do not need the history of the whole day.

Now a tiny problem: **you know the price of a share on each day. You may buy and sell many times, but you hold at most one share at a time. Find the largest profit.**

```text
prices = [3, 1, 4, 2, 5]
```

At the end of any day you are in one of two states:

- `free`: you have no share.
- `hold`: you have one share.

For each state, remember one number: the **most money** you can have while being in it. Your money starts at 0. Buying subtracts the price. Selling adds it. So `hold` is often negative.

Every day there are only two ways to reach each state:

- `free` today: you were `free` and did nothing, or you were `hold` and sold today.
- `hold` today: you were `hold` and did nothing, or you were `free` and bought today.

| Day | Price | free = max(old free, old hold + price) | hold = max(old hold, old free - price) |
|---|---|---|---|
| start | | 0 | impossible |
| 0 | 3 | 0 | max(impossible, 0 - 3) = -3 |
| 1 | 1 | max(0, -3 + 1) = 0 | max(-3, 0 - 1) = -1 |
| 2 | 4 | max(0, -1 + 4) = 3 | max(-1, 0 - 4) = -1 |
| 3 | 2 | max(3, -1 + 2) = 3 | max(-1, 3 - 2) = 1 |
| 4 | 5 | max(3, 1 + 5) = 6 | max(1, 3 - 5) = 1 |

The answer is `free` on the last day: **6**. It means: buy at 1, sell at 4, buy at 2, sell at 5.

**Why one number per state is enough.** Take two different histories that both end in `hold` tonight. From tomorrow on, they have exactly the same legal moves, and each move changes the money by the same amount. So the history with more money stays ahead forever. You can throw the other one away. Trying every plan costs exponential time. This keeps 2 numbers.

## 2. States, arrows and the diagram

The same rules as a picture:

```mermaid
flowchart LR
    F(("free")) -->|"buy: -price"| H(("hold"))
    H -->|"sell: +price"| F
    F -->|"wait: +0"| F
    H -->|"wait: +0"| H
```

A set of states with arrows like this is called a **state machine**. Each day you follow exactly one arrow. The DP rule reads straight off the picture:

```text
new value of a state = best over every arrow that points INTO it of
                       (old value of the arrow's source) + (gain on the arrow)
```

### How to build your own machine

1. **List the choices** at one step. Buy, sell, wait. Or: red, blue, green.
2. **Ask what you must remember.** "What about the past changes which choices are legal now, or what they earn?" Each different answer is one state.
3. **Draw one arrow per legal move**, and write its gain or cost on it. An illegal move has no arrow.
4. **Write one line of code per state**, using the arrows that point into it.
5. **Set the start values.** The real starting state gets 0. Every other state is impossible.
6. **Choose the end states.** Take the best value over the states in which you are allowed to finish.

A quick test for step 2: take two histories in the same state. If one may make a move that the other may not, or the same move earns a different amount, you are missing information. Split the state.

### Start values

| Goal | Start state | Impossible states | How arrows combine |
|---|---|---|---|
| Maximum | 0 | a very negative number | `max` |
| Minimum | 0 | a very large number | `min` |
| Number of ways | 1 | 0 | add |
| Yes or no | true | false | `or` |

## 3. The template

Keep one variable per state. Compute all new values from the old ones, then replace the old ones.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Unlimited trades, at most one share at a time. Money starts at 0.
long long bestProfit(const vector<int>& prices) {
    const long long NONE = LLONG_MIN / 4;  // "cannot be here", with room to add to it
    long long freeBest = 0;                // best money with no share
    long long holdBest = NONE;             // best money with one share
    for (int price : prices) {
        long long newFree = max(freeBest, holdBest + price);  // wait, or sell
        long long newHold = max(holdBest, freeBest - price);  // wait, or buy
        freeBest = newFree;                                   // both lines used yesterday's values
        holdBest = newHold;
    }
    return freeBest;  // a share that you never sell earns nothing
}

int main() {
    assert(bestProfit({3, 1, 4, 2, 5}) == 6);  // (4 - 1) + (5 - 2)
    assert(bestProfit({5, 4, 3}) == 0);        // falling prices: never buy
    assert(bestProfit({}) == 0);               // no days
    assert(bestProfit({1, 2, 3}) == 2);        // one long trade equals two short ones
    cout << "All tests passed\n";
}
```

This runs in O(n) time and O(1) space. To adapt it, you change the list of states and the arrows. The loop stays the same.

## 4. The stock family: one machine, many rules

Each stock problem below is the base machine with a small change. Find the rule, then change the states or the arrows.

| Problem | Rule | States | Change to the machine | Solved in |
|---|---|---|---|---|
| LeetCode 121 | one trade | `free`, `hold`, `done` | After selling, there is no buy arrow | [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md) |
| LeetCode 122 | unlimited trades | `free`, `hold` | The base machine | [Greedy foundations](../06-recursion-backtracking-greedy/06-greedy-foundations.md) |
| LeetCode 714 | fee per trade | `free`, `hold` | The sell arrow earns `price - fee` | P1 |
| LeetCode 309 | rest one day after selling | `free`, `hold`, `sold` | Selling leads to `sold`, which has no buy arrow | P2 |
| LeetCode 123 | at most 2 trades | 5 states in a chain | Count the trades in the state | P5 |
| LeetCode 188 | at most k trades | 2k + 1 states in a chain | The same chain, longer | P6 |

The chain for "at most 2 trades". Every state also has a "wait" arrow to itself:

```text
        buy          sell           buy          sell
free0 -------> hold1 -------> free1 -------> hold2 -------> free2
```

There is no arrow out of `free2` except waiting. That is how the limit is enforced.

### The whole family in one program

You can write the loop once and describe each variant as a list of arrows. This is the best way to see that only the machine changes. In an interview you usually write the short, special version from the solved problems.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// One arrow of the machine. Money changes by sign * price - fee.
// sign is -1 for buy, +1 for sell and 0 for waiting.
struct Arrow {
    int from, to, sign, fee;
};

// State 0 is the start. Returns the best money over the states listed in `ends`.
long long runMachine(const vector<int>& prices, int stateCount,
                     const vector<Arrow>& arrows, const vector<int>& ends) {
    const long long NONE = LLONG_MIN / 4;
    vector<long long> best(stateCount, NONE);
    best[0] = 0;
    for (int price : prices) {
        vector<long long> updated(stateCount, NONE);  // a fresh array: only old values are read
        for (const Arrow& a : arrows)
            if (best[a.from] != NONE)
                updated[a.to] = max(updated[a.to], best[a.from] + (long long)a.sign * price - a.fee);
        best = updated;
    }
    long long answer = NONE;
    for (int state : ends) answer = max(answer, best[state]);
    return answer;
}

long long unlimited(const vector<int>& prices, int fee) {  // 0 = free, 1 = hold
    return runMachine(prices, 2, {{0, 0, 0, 0}, {1, 1, 0, 0}, {0, 1, -1, 0}, {1, 0, 1, fee}}, {0});
}

long long cooldown(const vector<int>& prices) {  // 0 = free, 1 = hold, 2 = sold
    return runMachine(prices, 3,
                      {{0, 0, 0, 0}, {1, 1, 0, 0}, {0, 1, -1, 0}, {1, 2, 1, 0}, {2, 0, 0, 0}},
                      {0, 2});
}

long long atMost(const vector<int>& prices, int k) {  // state 2t = free, 2t + 1 = hold
    vector<Arrow> arrows;
    vector<int> ends;
    for (int s = 0; s <= 2 * k; s++) {
        arrows.push_back({s, s, 0, 0});  // wait
        if (s < 2 * k) arrows.push_back({s, s + 1, s % 2 == 0 ? -1 : 1, 0});
        if (s % 2 == 0) ends.push_back(s);  // finish only without a share
    }
    return runMachine(prices, 2 * k + 1, arrows, ends);
}

int main() {
    vector<int> prices = {1, 3, 2, 8, 4, 9};  // the same prices under different rules
    assert(atMost(prices, 1) == 8);           // 9 - 1
    assert(atMost(prices, 2) == 12);          // (8 - 1) + (9 - 4)
    assert(unlimited(prices, 0) == 13);       // (3 - 1) + (8 - 2) + (9 - 4)
    assert(unlimited(prices, 2) == 8);        // (8 - 1 - 2) + (9 - 4 - 2)
    assert(cooldown(prices) == 8);            // buy at 1, sell at 9
    assert(atMost(prices, 0) == 0);           // no trades allowed
    assert(cooldown({}) == 0);                // no days
    cout << "All tests passed\n";
}
```

With S states and A arrows, this costs O(n * (S + A)) time and O(S + A) space.

## 5. Painting problems

The shape is: items stand in a row, each gets one of a few colors, each (item, color) pair has a cost, and a rule limits neighbors.

The state is **the color of the last item**, because that is all the rule looks at. With three colors and "neighbors must differ", each color has an arrow to the other two:

```mermaid
flowchart LR
    R(("red")) <--> B(("blue"))
    B <--> G(("green"))
    G <--> R
```

```text
dp[i][c] = cost[i][c] + min over every color d != c of dp[i - 1][d]
```

Here `dp[i][c]` is the cheapest way to paint items `0` to `i` when item `i` has color `c`. P3 traces it, and P7 makes it fast for k colors.

Greedy does not work. With costs `[[1, 2, 100], [1, 100, 100]]`, taking the cheapest color first pays 1, then 100, for 101. Paying 2 first and then 1 gives 3.

When the rule changes, the state changes:

| Rule | State after item i |
|---|---|
| Neighbors must differ | color of item i |
| No three neighbors in a row may share a color | whether the last two items match (for counting), or color plus run length (for costs) |
| The row must have exactly t blocks (a block is a longest run of neighbors with one color) | color of item i, and the number of blocks so far |
| A grid with few rows, painted column by column | the colors of the whole last column, see [Bitmask DP](12-bitmask-dp.md) |

**A counting example.** Paint 3 fence posts with k = 2 colors. No three neighboring posts may share a color. Count the paintings in two groups: `same` (the last two posts match) and `diff` (all others). One post has nothing to match, so it starts with `same = 0` and `diff = k`.

- A new post with the **same** color as the previous one is allowed only after `diff`: `newSame = diff`.
- A new post with a **different** color has k - 1 choices after either state: `newDiff = (same + diff) * (k - 1)`.

| Posts | same | diff | Total |
|---|---|---|---|
| 1 | 0 | 2 | 2 |
| 2 | 2 | 2 | 4 |
| 3 | 2 | 4 | 6 |

The total is 6: all 2^3 = 8 paintings except the two that use one color only.

## 6. Counting strings with rules

"How many strings of length n obey this rule?" Build a machine that reads the string one letter at a time. Replace `max` with **add**. Such counts grow very fast, so problems often ask for the count **modulo** 10^9 + 7: the remainder after dividing by that number.

Tiny example: count strings of `0` and `1` with no two `1`s next to each other. Only one fact matters: is the last letter a `1`?

```mermaid
flowchart LR
    A(("last is not 1")) -->|"add 0"| A
    A -->|"add 1"| B(("last is 1"))
    B -->|"add 0"| A
```

| Length | Ways ending "not 1" | Ways ending "1" | Total |
|---|---|---|---|
| 0 | 1 (the empty string) | 0 | 1 |
| 1 | 1 | 1 | 2 |
| 2 | 1 + 1 = 2 | 1 | 3 |
| 3 | 2 + 1 = 3 | 2 | 5 |
| 4 | 3 + 2 = 5 | 3 | 8 |

Counting is correct only if **each valid string follows exactly one path**. Here that is true, because from each state, each letter has at most one arrow. A forbidden letter simply has no arrow.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// next[s] holds one target state for each letter that is allowed in state s.
long long countStrings(int n, const vector<vector<int>>& next, int start) {
    const long long MOD = 1000000007;
    vector<long long> ways(next.size(), 0);
    ways[start] = 1;
    for (int length = 0; length < n; length++) {
        vector<long long> updated(next.size(), 0);
        for (int state = 0; state < (int)next.size(); state++)
            for (int target : next[state])
                updated[target] = (updated[target] + ways[state]) % MOD;
        ways = updated;
    }
    long long total = 0;  // here every state is a legal place to stop
    for (long long w : ways) total = (total + w) % MOD;
    return total;
}

int main() {
    vector<vector<int>> noTwoOnes = {{0, 1}, {0}};
    assert(countStrings(0, noTwoOnes, 0) == 1);  // the empty string
    assert(countStrings(4, noTwoOnes, 0) == 8);
    for (int n = 1; n <= 12; n++) {              // compare with trying every string
        int good = 0;
        for (int mask = 0; mask < (1 << n); mask++)
            if ((mask & (mask >> 1)) == 0) good++;
        assert(countStrings(n, noTwoOnes, 0) == good);
    }
    // Letters a and b, never three equal letters in a row.
    // States: 0 = empty, 1 = "a", 2 = "aa", 3 = "b", 4 = "bb".
    vector<vector<int>> noTriple = {{1, 3}, {2, 3}, {3}, {4, 1}, {1}};
    assert(countStrings(3, noTriple, 0) == 6);   // 8 strings minus "aaa" and "bbb"
    assert(countStrings(4, noTriple, 0) == 10);
    cout << "All tests passed\n";
}
```

With S states and A arrows, the time is O(n * (S + A)) and the space is O(S + A).

### How to choose the state for a string rule

Remember only as much of the **end** of the string as can still matter.

| Rule | State | Number of states |
|---|---|---|
| No two `1`s in a row | is the last letter a `1`? | 2 |
| Never 3 `L`s in a row | length of the `L` run at the end: 0, 1, 2 | 3 |
| At most one `A` in total | has an `A` appeared? | 2 |
| Both of the two rules above | the pair of the two facts | 3 * 2 = 6 |
| Never contains `"abc"` | how much of `"abc"` the end matches: 0, 1, 2 letters | 3 |
| Each vowel may be followed only by some vowels | the last vowel | 5, see [Counting and probability DP](14-counting-and-probability-dp.md) |

Be careful in the `"abc"` row. After `"ab"`, reading `a` leads to "matched 1", not "matched 0", because this new `a` may start the word.

## 7. Briefly: assembly line scheduling

**What it is.** A factory has two lines. A product must pass stations 0 to n - 1 in order. At each station index you choose line 0 or line 1. Staying on a line is free. Changing lines costs a transfer time. Entering and leaving also cost time. Find the shortest total time.

```text
                    station 0   station 1   station 2
line 0   enter 2        7           9           3        exit 3
line 1   enter 4        8           5           6        exit 2

changing line 0 -> 1 costs:  2 after station 0,  3 after station 1
changing line 1 -> 0 costs:  2 after station 0,  1 after station 1
```

The state is the line you are on.

| Station | Fastest time, finishing on line 0 | Fastest time, finishing on line 1 |
|---|---|---|
| 0 | 2 + 7 = 9 | 4 + 8 = 12 |
| 1 | min(9, 12 + 2) + 9 = 18 | min(12, 9 + 2) + 5 = 16 |
| 2 | min(18, 16 + 1) + 3 = 20 | min(16, 18 + 3) + 6 = 22 |

Add the exit times: min(20 + 3, 22 + 2) = **23**. The best route changes lines twice.

**When it applies.** Any problem with a few parallel lanes, modes or machines, where you pick one at each step and switching costs extra.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// a[line][j]: time at station j. t[line][j]: time to leave `line` after station j.
// There must be at least one station.
long long fastestRoute(const array<int, 2>& enter, const vector<vector<int>>& a,
                       const vector<vector<int>>& t, const array<int, 2>& leave) {
    long long on0 = (long long)enter[0] + a[0][0];
    long long on1 = (long long)enter[1] + a[1][0];
    for (int j = 1; j < (int)a[0].size(); j++) {
        long long new0 = min(on0, on1 + t[1][j - 1]) + a[0][j];
        long long new1 = min(on1, on0 + t[0][j - 1]) + a[1][j];
        on0 = new0;
        on1 = new1;
    }
    return min(on0 + leave[0], on1 + leave[1]);
}

int main() {
    assert(fastestRoute({2, 4}, {{7, 9, 3}, {8, 5, 6}}, {{2, 3}, {2, 1}}, {3, 2}) == 23);
    assert(fastestRoute({2, 4}, {{7}, {8}}, {{}, {}}, {3, 2}) == 12);  // one station
    assert(fastestRoute({0, 0}, {{1, 100}, {100, 1}}, {{1000}, {1000}}, {0, 0}) == 101);
    cout << "All tests passed\n";
}
```

O(n) time, one step per station. O(1) extra space.

## 8. Solved problems

### P1. Best Time to Buy and Sell Stock with Transaction Fee ([LeetCode 714](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/), Medium)

**Problem:** You know a share price for each day and a fee. You may trade as often as you like, hold at most one share, and pay the fee once per trade (one buy plus one sell). Find the largest profit.

**Example:** `prices = [1, 3, 2, 8, 4, 9]`, `fee = 2` gives `8`: (8 - 1 - 2) + (9 - 4 - 2).

**Pattern:** State machine DP

**How to recognize it:** You act day by day. What you may do today depends on one fact: do you hold a share? The fee changes what an action earns, not which actions are legal.

**Brute force:** On every day, try both "act" and "wait". That is O(2^n) time and O(n) stack space.

**Key idea:** Use the base machine. Subtract the fee on the **sell** arrow. A small rise is now not worth a separate trade, and the `max` handles that choice for you.

**Dry run:**

| Price | hold = max(old hold, old free - price) | free = max(old free, old hold + price - 2) |
|---|---|---|
| 1 | -1 | 0 |
| 3 | max(-1, -3) = -1 | max(0, -1 + 1) = 0 |
| 2 | max(-1, -2) = -1 | max(0, -1 + 0) = 0 |
| 8 | max(-1, -8) = -1 | max(0, -1 + 6) = 5 |
| 4 | max(-1, 5 - 4) = 1 | max(5, -1 + 2) = 5 |
| 9 | max(1, 5 - 9) = 1 | max(5, 1 + 7) = 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxProfit(vector<int>& prices, int fee) {
        const int NONE = INT_MIN / 2;
        int freeBest = 0, holdBest = NONE;
        for (int price : prices) {
            int newFree = max(freeBest, holdBest + price - fee);  // the fee is paid only here
            int newHold = max(holdBest, freeBest - price);
            freeBest = newFree;
            holdBest = newHold;
        }
        return freeBest;
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 3, 2, 8, 4, 9}, b = {1, 3, 7, 5, 10, 3}, c = {5}, d = {1, 4, 2, 5};
    assert(solution.maxProfit(a, 2) == 8);
    assert(solution.maxProfit(b, 3) == 6);
    assert(solution.maxProfit(c, 1) == 0);  // one day
    assert(solution.maxProfit(d, 3) == 1);  // hold through the dip: two trades would earn 0
    assert(solution.maxProfit(a, 50) == 0); // the fee is larger than any rise
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each day does constant work. O(1) space.

**Edge cases:** one day; falling prices; a fee larger than every rise.

**Follow-up:** "May you pay the fee when you buy instead?" Yes. Every sale that counts has exactly one buy before it, and you finish without a share. So the total fee is the same. Charge it on one of the two arrows, never both.

### P2. Best Time to Buy and Sell Stock with Cooldown ([LeetCode 309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/), Medium)

**Problem:** Trade as often as you like and hold at most one share. After you sell, you cannot buy on the next day. Find the largest profit.

**Example:** `[1, 2, 3, 0, 2]` gives `3`: buy at 1, sell at 2, rest on the day with price 3, buy at 0, sell at 2.

**Pattern:** State machine DP

**How to recognize it:** "Cooldown" is a rule that links today's choice to yesterday's action. So "do I hold a share?" is no longer enough. You must also know "did I just sell?"

**Brute force:** Try every legal sequence of actions: O(2^n) time, O(n) stack space.

**Key idea:** Add a third state, `sold`, which means "I sold today". It has no buy arrow. Its only arrow goes to `free`, so one full day passes before you can buy.

```mermaid
flowchart LR
    F(("free")) -->|"wait"| F
    F -->|"buy: -price"| H(("hold"))
    H -->|"wait"| H
    H -->|"sell: +price"| S(("sold"))
    S -->|"cool down"| F
```

**Dry run:** "-" means the state is still impossible.

| Price | hold = max(old hold, old free - price) | sold = old hold + price | free = max(old free, old sold) |
|---|---|---|---|
| 1 | -1 | - | 0 |
| 2 | max(-1, -2) = -1 | -1 + 2 = 1 | 0 |
| 3 | max(-1, -3) = -1 | -1 + 3 = 2 | max(0, 1) = 1 |
| 0 | max(-1, 1 - 0) = 1 | -1 + 0 = -1 | max(1, 2) = 2 |
| 2 | max(1, 2 - 2) = 1 | 1 + 2 = 3 | max(2, -1) = 2 |

You may finish in `free` or in `sold`. The answer is max(2, 3) = **3**.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxProfit(vector<int>& prices) {
        const int NONE = INT_MIN / 2;
        int freeBest = 0, holdBest = NONE, soldBest = NONE;
        for (int price : prices) {
            int newHold = max(holdBest, freeBest - price);  // buy only from free, never from sold
            int newSold = holdBest + price;
            int newFree = max(freeBest, soldBest);          // yesterday's sale has now cooled down
            holdBest = newHold;
            soldBest = newSold;
            freeBest = newFree;
        }
        return max(freeBest, soldBest);
    }
};

int main() {
    Solution solution;
    vector<int> a = {1, 2, 3, 0, 2}, b = {1}, c = {2, 1}, d = {1, 4, 2, 7}, e = {1, 2, 4};
    assert(solution.maxProfit(a) == 3);
    assert(solution.maxProfit(b) == 0);  // one day
    assert(solution.maxProfit(c) == 0);  // falling prices
    assert(solution.maxProfit(d) == 6);  // without the cooldown it would be 3 + 5 = 8
    assert(solution.maxProfit(e) == 3);  // the answer ends in "sold"
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

**Edge cases:** one day; the best last action is a sale on the last day.

**Follow-up:** "What if the cooldown is d days?" Keep `freeBest` for every day in an array, where it means "no share at the end of that day". A buy on day i reads the value of day `i - d - 1` (0 if that day is before the start). Time stays O(n). Space is O(n), or O(d) with a circular array.

### P3. Paint House ([LeetCode 256](https://leetcode.com/problems/paint-house/), Medium, Premium)

**Problem:** Paint a row of houses, each red, blue or green. `costs[i]` holds the three prices for house i. Neighbors must differ. Find the smallest total cost.

**Example:** `[[17, 2, 17], [16, 16, 5], [14, 3, 19]]` gives `10`: blue 2, green 5, blue 3.

**Pattern:** State machine DP

**How to recognize it:** A row of items, a few choices per item, and a rule only between neighbors. The next house needs to know just one thing: the color before it.

**Brute force:** There are 3 * 2^(n - 1) legal paintings, so trying all of them is exponential.

**Key idea:** Keep three numbers: the cheapest painting so far that **ends** in each color. A color extends the cheaper of the other two. Before the first house there is no previous color to avoid, so all three numbers start at 0.

**Dry run:**

| House | Costs | red | blue | green |
|---|---|---|---|---|
| 0 | 17, 2, 17 | 17 | 2 | 17 |
| 1 | 16, 16, 5 | 16 + min(2, 17) = 18 | 16 + min(17, 17) = 33 | 5 + min(17, 2) = 7 |
| 2 | 14, 3, 19 | 14 + min(33, 7) = 21 | 3 + min(18, 7) = 10 | 19 + min(18, 33) = 37 |

The answer is the smallest value in the last row: **10**.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minCost(vector<vector<int>>& costs) {
        int red = 0, blue = 0, green = 0;  // before the first house, nothing has been paid
        for (const vector<int>& house : costs) {
            int newRed = house[0] + min(blue, green);
            int newBlue = house[1] + min(red, green);
            int newGreen = house[2] + min(red, blue);
            red = newRed;
            blue = newBlue;
            green = newGreen;
        }
        return min({red, blue, green});
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{17, 2, 17}, {16, 16, 5}, {14, 3, 19}};
    vector<vector<int>> b = {{7, 6, 2}}, c = {{1, 2, 100}, {1, 100, 100}}, d = {{5, 5, 5}, {5, 5, 5}};
    assert(solution.minCost(a) == 10);
    assert(solution.minCost(b) == 2);   // one house
    assert(solution.minCost(c) == 3);   // taking the cheapest color first would pay 101
    assert(solution.minCost(d) == 10);  // all prices equal
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with constant work per house. O(1) space.

**Edge cases:** one house; equal prices; a cheap color that you must give up now to use it next.

**Follow-up:** "Print the colors, not only the cost." Store, for every house and color, which previous color gave the minimum. Start from the cheapest final color and walk back. That needs O(n) space.

### P4. Maximum Alternating Subsequence Sum ([LeetCode 1911](https://leetcode.com/problems/maximum-alternating-subsequence-sum/), Medium)

**Problem:** Choose a subsequence (keep the order, skip any items). Add the 1st, 3rd, 5th chosen numbers and subtract the 2nd, 4th, and so on. Find the largest result. All numbers are positive.

**Example:** `[4, 2, 5, 3]` gives `7`: choose 4, 2, 5, so 4 - 2 + 5.

**Pattern:** State machine DP

**How to recognize it:** "Subsequence" means take or skip each item. The sign of the next taken item depends only on whether you have taken an **even** or **odd** number so far.

**Brute force:** Try all 2^n subsequences and sum each one: O(n * 2^n) time.

**Key idea:** Two states. From `even`, taking x adds x and moves to `odd`. From `odd`, taking x subtracts x and moves back to `even`. Skipping keeps the state.

```mermaid
flowchart LR
    E(("even count")) -->|"take: +x"| O(("odd count"))
    O -->|"take: -x"| E
    E -->|"skip"| E
    O -->|"skip"| O
```

**Dry run:**

| x | odd = max(old odd, old even + x) | even = max(old even, old odd - x) |
|---|---|---|
| start | impossible | 0 |
| 4 | 0 + 4 = 4 | 0 |
| 2 | max(4, 0 + 2) = 4 | max(0, 4 - 2) = 2 |
| 5 | max(4, 2 + 5) = 7 | max(2, 4 - 5) = 2 |
| 3 | max(7, 2 + 3) = 7 | max(2, 7 - 3) = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long maxAlternatingSum(vector<int>& nums) {
        const long long NONE = LLONG_MIN / 4;
        long long even = 0, odd = NONE;  // best sum, by how many items are taken
        for (int x : nums) {
            long long newOdd = max(odd, even + x);
            long long newEven = max(even, odd - x);
            odd = newOdd;
            even = newEven;
        }
        return max(even, odd);
    }
};

int main() {
    Solution solution;
    vector<int> a = {4, 2, 5, 3}, b = {5, 6, 7, 8}, c = {6, 2, 1, 2, 4, 5}, d = {9};
    assert(solution.maxAlternatingSum(a) == 7);
    assert(solution.maxAlternatingSum(b) == 8);   // take only the largest
    assert(solution.maxAlternatingSum(c) == 10);  // 6 - 1 + 5
    assert(solution.maxAlternatingSum(d) == 9);
    vector<int> big;                              // 100000, 1, 100000, 1, ...
    for (int i = 0; i < 100000; i++) big.push_back(i % 2 == 0 ? 100000 : 1);
    assert(solution.maxAlternatingSum(big) == 4999950001LL);  // 50000 highs minus 49999 ones
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

**Edge cases:** one element; an increasing array; a result too large for `int`.

**Follow-up:** "Do you see a stock problem here?" Taking `+x` is selling at x, and taking `-x` is buying at x. You start with one share that cost nothing. So the answer is `nums[0]` plus every rise between neighbors.

### P5. Best Time to Buy and Sell Stock III ([LeetCode 123](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/), Hard)

**Problem:** Find the largest profit with **at most two** trades. You must sell before you buy again.

**Example:** `[3, 3, 5, 0, 0, 3, 1, 4]` gives `6`: buy at 0 and sell at 3, then buy at 1 and sell at 4.

**Pattern:** State machine DP

**How to recognize it:** "At most two" is a limit on actions. `hold` alone cannot tell you whether another buy is allowed, so the state must also say which trade you are in.

**Brute force:** Try every choice of two buy days and two sell days: O(n^4) time.

**Key idea:** Four states in a chain: `hold1`, `free1`, `hold2`, `free2` (the chain in section 4). Each one is fed by itself or by the state before it.

Here you may update the four values **in place**, in chain order. A line may then read a value from today, which means two actions on one day at one price. Such a pair (buy then sell, or sell then buy) adds 0. Removing it gives a legal plan with the same money and no extra trades. So no false profit appears. No real profit is lost either: a value from today is never smaller than yesterday's, and every line takes a `max`.

**Dry run:**

| Price | hold1 | free1 | hold2 | free2 |
|---|---|---|---|---|
| 3 | -3 | 0 | -3 | 0 |
| 3 | -3 | 0 | -3 | 0 |
| 5 | -3 | 2 | -3 | 2 |
| 0 | 0 | 2 | 2 | 2 |
| 0 | 0 | 2 | 2 | 2 |
| 3 | 0 | 3 | 2 | 5 |
| 1 | 0 | 3 | 2 | 5 |
| 4 | 0 | 4 | 2 | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxProfit(vector<int>& prices) {
        const int NONE = INT_MIN / 2;
        int hold1 = NONE, free1 = 0, hold2 = NONE, free2 = 0;
        for (int price : prices) {
            hold1 = max(hold1, -price);         // first buy: you start with money 0
            free1 = max(free1, hold1 + price);  // first sale
            hold2 = max(hold2, free1 - price);  // second buy, paid from the first profit
            free2 = max(free2, hold2 + price);  // second sale
        }
        return free2;  // it also covers plans with one trade or none
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 3, 5, 0, 0, 3, 1, 4}, b = {1, 2, 3, 4, 5}, c = {7, 6, 4, 3, 1}, d = {5};
    vector<int> e = {1, 2, 4, 2, 5, 7, 2, 4, 9, 0};
    assert(solution.maxProfit(a) == 6);
    assert(solution.maxProfit(b) == 4);   // one trade is enough
    assert(solution.maxProfit(c) == 0);
    assert(solution.maxProfit(d) == 0);
    assert(solution.maxProfit(e) == 13);  // (7 - 1) + (9 - 2)
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, four updates per day. O(1) space.

**Edge cases:** one trade is best; no profitable trade; one day.

**Follow-up:** "Solve it without states." Compute the best single trade in each prefix and in each suffix, then try every split point. That is O(n) time and O(n) space, see [Left and right scans](../05-core-patterns/22-left-and-right-scans.md). It does not grow well to k trades. The chain does.

### P6. Best Time to Buy and Sell Stock IV ([LeetCode 188](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/), Hard)

**Problem:** Find the largest profit with at most `k` trades, holding at most one share.

**Example:** `k = 2`, `prices = [3, 2, 6, 5, 0, 3]` gives `7`: (6 - 2) + (3 - 0).

**Pattern:** State machine DP

**How to recognize it:** The same words as P5, but the limit is now an input. So the chain becomes two arrays indexed by the trade number.

**Brute force:** Try every choice of up to 2k days. The count grows like n^(2k).

**Key idea:** `holdBest[t]` is the best money while holding the share of trade t. `freeBest[t]` is the best money with no share after at most t trades. Trade t is bought from `freeBest[t - 1]`.

One more fact: a profitable trade needs two days of its own. Two trades that share a day can be merged into one. So more than n / 2 trades never help. If `k >= n / 2`, the limit does nothing, and you can add every rise.

**Dry run** with `k = 2`:

| Price | holdBest[1] | freeBest[1] | holdBest[2] | freeBest[2] |
|---|---|---|---|---|
| 3 | -3 | 0 | -3 | 0 |
| 2 | -2 | 0 | -2 | 0 |
| 6 | -2 | 4 | -2 | 4 |
| 5 | -2 | 4 | -1 | 4 |
| 0 | 0 | 4 | 4 | 4 |
| 3 | 0 | 4 | 4 | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxProfit(int k, vector<int>& prices) {
        int n = prices.size();
        if (k >= n / 2) {  // the limit can never stop a useful trade
            int profit = 0;
            for (int day = 1; day < n; day++) profit += max(0, prices[day] - prices[day - 1]);
            return profit;
        }
        const int NONE = INT_MIN / 2;
        vector<int> holdBest(k + 1, NONE), freeBest(k + 1, 0);  // freeBest[0] stays 0
        for (int price : prices) {
            for (int t = 1; t <= k; t++) {  // in place is safe, as explained in P5
                holdBest[t] = max(holdBest[t], freeBest[t - 1] - price);
                freeBest[t] = max(freeBest[t], holdBest[t] + price);
            }
        }
        return freeBest[k];
    }
};

int main() {
    Solution solution;
    vector<int> a = {2, 4, 1}, b = {3, 2, 6, 5, 0, 3}, c = {5}, d = {1, 3, 2, 8, 4, 9};
    assert(solution.maxProfit(2, a) == 2);
    assert(solution.maxProfit(2, b) == 7);
    assert(solution.maxProfit(1, b) == 4);     // one trade: 6 - 2
    assert(solution.maxProfit(1, c) == 0);     // one day
    assert(solution.maxProfit(2, d) == 12);    // the limit matters here
    assert(solution.maxProfit(100, d) == 13);  // the shortcut for a large k
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * min(k, n)) time, because the loop over t runs only when k < n / 2. O(min(k, n)) space.

**Edge cases:** `k = 0` gives 0; one day; a huge k, which would waste memory without the shortcut.

**Follow-up:** "Which days did you trade?" The two rows are not enough. Keep the full table over days and trades, O(nk) space, and walk backwards from the final value.

### P7. Paint House II ([LeetCode 265](https://leetcode.com/problems/paint-house-ii/), Hard, Premium)

**Problem:** The same as P3, but with `k` colors, where `k >= 2`. Find the smallest total cost.

**Example:** `[[1, 5, 3], [2, 9, 4]]` gives `5`, for example 1 + 4.

**Pattern:** State machine DP

**How to recognize it:** Painting with "neighbors differ", and an `n x k` cost table, so the number of colors is not fixed at 3. The follow-up asks for O(nk), so comparing every pair of colors is too slow for the interviewer.

**Brute force:** The direct DP scans all other colors for each (house, color): O(n k^2) time. (Trying all paintings is exponential.)

**Key idea:** Almost every color wants the same number: the **smallest** total of the previous house. Only the color that produced it cannot use it, and takes the **second smallest**. So remember three things: smallest, second smallest, and the color of the smallest.

**Dry run:**

| House | Total for colors 0, 1, 2 | smallest (color) | second |
|---|---|---|---|
| 0 | 1, 5, 3 | 1 (color 0) | 3 |
| 1 | 2 + 3 = 5, 9 + 1 = 10, 4 + 1 = 5 | 5 (color 0) | 5 |

The answer is the final smallest value, **5**.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minCostII(vector<vector<int>>& costs) {
        int best = 0, second = 0, bestColor = -1;  // before the first house
        for (const vector<int>& house : costs) {
            int newBest = INT_MAX, newSecond = INT_MAX, newColor = -1;
            for (int c = 0; c < (int)house.size(); c++) {
                // Only bestColor may not use the smallest. On a tie, second equals best.
                int total = house[c] + (c == bestColor ? second : best);
                if (total < newBest) {
                    newSecond = newBest;
                    newBest = total;
                    newColor = c;
                } else if (total < newSecond) {
                    newSecond = total;
                }
            }
            best = newBest;
            second = newSecond;
            bestColor = newColor;
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> a = {{1, 5, 3}, {2, 9, 4}}, b = {{1, 3}, {2, 4}}, c = {{4, 2, 9}};
    vector<vector<int>> d = {{1, 1, 9}, {1, 9, 9}}, e = {{1, 5}, {1, 50}, {1, 5}};
    assert(solution.minCostII(a) == 5);
    assert(solution.minCostII(b) == 5);
    assert(solution.minCostII(c) == 2);   // one house
    assert(solution.minCostII(d) == 2);   // two colors tie on the first house
    assert(solution.minCostII(e) == 11);  // colors 1, 0, 1 beat 0, 1, 0
    cout << "All tests passed\n";
}
```

**Complexity:** O(nk) time, because each house scans its k colors once. O(1) extra space.

**Edge cases:** one house; ties for the smallest; k = 2, where the colors must alternate. With k = 1 and two or more houses there is no legal painting.

**Follow-up:** "Where else does this trick work?" Any "pick one per row, not the same column as the row above" problem, such as [Minimum Falling Path Sum II](https://leetcode.com/problems/minimum-falling-path-sum-ii/) (LeetCode 1289, free).

### P8. Student Attendance Record II ([LeetCode 552](https://leetcode.com/problems/student-attendance-record-ii/), Hard)

**Problem:** A record is a string of `A` (absent), `L` (late) and `P` (present). It is good if it has fewer than 2 `A` in total and never 3 `L` in a row. Count the good records of length `n`, modulo 10^9 + 7.

**Example:** `n = 2` gives `8`: all 9 records except `"AA"`.

**Pattern:** State machine DP

**How to recognize it:** "How many strings of length n", with rules, and a modulo. One rule limits a total, the other limits a run. Both need only a tiny memory.

**Brute force:** Build all 3^n records and check each one: O(n * 3^n) time.

**Key idea:** The state is the pair (number of `A` so far: 0 or 1, length of the `L` run at the end: 0, 1 or 2). That is 6 states. A letter that would break a rule has no arrow.

| Letter | From state (a, run) | Goes to | Allowed when |
|---|---|---|---|
| `P` | any | (a, 0), the run is broken | always |
| `A` | (0, run) | (1, 0) | no `A` yet |
| `L` | (a, run) | (a, run + 1) | run < 2 |

**Dry run:** each cell counts the records that end in that state.

| n | (0,0) | (0,1) | (0,2) | (1,0) | (1,1) | (1,2) | Total |
|---|---|---|---|---|---|---|---|
| 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 | 1 | 0 | 0 | 3 |
| 2 | 2 | 1 | 1 | 3 | 1 | 0 | 8 |
| 3 | 4 | 2 | 1 | 8 | 3 | 1 | 19 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int checkRecord(int n) {
        const long long MOD = 1000000007;
        long long ways[2][3] = {{1, 0, 0}, {0, 0, 0}};  // ways[absences][late run]
        for (int day = 0; day < n; day++) {
            long long updated[2][3] = {};
            auto add = [&](int a, int run, long long w) {
                updated[a][run] = (updated[a][run] + w) % MOD;
            };
            for (int a = 0; a < 2; a++) {
                for (int run = 0; run < 3; run++) {
                    long long w = ways[a][run];
                    add(a, 0, w);                        // P
                    if (a == 0) add(1, 0, w);            // A
                    if (run < 2) add(a, run + 1, w);     // L
                }
            }
            memcpy(ways, updated, sizeof(ways));
        }
        long long total = 0;  // all 6 states are legal places to stop
        for (int a = 0; a < 2; a++)
            for (int run = 0; run < 3; run++) total = (total + ways[a][run]) % MOD;
        return total;
    }
};

int bruteForce(int n) {  // checks all 3^n records, for small n only
    int codes = 1, good = 0;
    for (int i = 0; i < n; i++) codes *= 3;
    for (int code = 0; code < codes; code++) {
        string record;
        for (int i = 0, rest = code; i < n; i++, rest /= 3) record += "PAL"[rest % 3];
        if (count(record.begin(), record.end(), 'A') < 2 && record.find("LLL") == string::npos)
            good++;
    }
    return good;
}

int main() {
    Solution solution;
    assert(solution.checkRecord(1) == 3);
    assert(solution.checkRecord(2) == 8);
    assert(solution.checkRecord(3) == 19);  // 27, minus 7 with two or more 'A', minus "LLL"
    for (int n = 1; n <= 8; n++) assert(solution.checkRecord(n) == bruteForce(n));
    assert(solution.checkRecord(10101) == 183236316);  // large n, needs the modulo
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each of n letters updates 6 states. O(1) space.

**Edge cases:** `n = 1`; large n, where a missing modulo overflows.

**Follow-up:** "What if n is 10^18?" The arrows are the same at every step, so write them as a 6 by 6 matrix and raise it to the power n. That is O(6^3 * log n), see [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md).

## Common pitfalls

1. **Reading a value you already changed.** In the cooldown problem, computing `sold` first and then `free = max(free, sold)` lets you buy the very next day. On `[1, 2, 3, 0, 2]` it returns 4 instead of 3. Fix: compute all new values from copies of the old ones.
2. **Starting an impossible state at 0.** With `hold = 0` you own a free share. On `[5, 6]` the base machine returns 6 instead of 1. Fix: start impossible states at "none".
3. **Overflow from the sentinel** (the special value that means "impossible"). `INT_MIN + price - fee` can pass below the `int` range, and `INT_MAX + cost` goes above it. Fix: use `INT_MIN / 2` or `INT_MAX / 2`, or `long long` with room to spare.
4. **Counting one thing twice.** A trade is one buy plus one sell. Charge the fee, or increase the trade count, on one of the two arrows only.
5. **Finishing in the wrong state.** In the cooldown problem, returning only `free` gives 0 on `[1, 2]`, but the answer is 1, held in `sold`. Fix: list the legal end states and take the best.
6. **Keeping only the smallest in k color painting.** Every color then adds the same minimum, even the color that produced it. On `[[1, 5], [1, 50]]` this gives 2, but the answer is 6. Fix: also keep the second smallest.
7. **Counting a string twice.** If one string can follow two paths through your machine, it is counted twice. Give each (state, letter) pair at most one arrow.
8. **Taking the modulo only at the end.** The counts overflow long before that. Reduce after every addition.

## Practice list

- [ ] [Maximum Length of Subarray With Positive Product](https://leetcode.com/problems/maximum-length-of-subarray-with-positive-product/) (LeetCode 1567, Medium): keep the longest piece ending here with a positive product, and with a negative one.
- [ ] [Flip String to Monotone Increasing](https://leetcode.com/problems/flip-string-to-monotone-increasing/) (LeetCode 926, Medium): states are "still in the 0 part" and "already in the 1 part".
- [ ] [Minimum Deletions to Make String Balanced](https://leetcode.com/problems/minimum-deletions-to-make-string-balanced/) (LeetCode 1653, Medium): has the kept string reached its `b` part?
- [ ] [Count Number of Ways to Place Houses](https://leetcode.com/problems/count-number-of-ways-to-place-houses/) (LeetCode 2320, Medium): count one side, then square it.
- [ ] [Minimum Sideway Jumps](https://leetcode.com/problems/minimum-sideway-jumps/) (LeetCode 1824, Medium): the state is the lane.
- [ ] [Best Time to Buy and Sell Stock V](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-v/) (LeetCode 3573, Medium): add a mode for "sold first, must buy back". A new trade cannot start on the day the last one closes, so do not reuse today's values.
- [ ] [Paint House IV](https://leetcode.com/problems/paint-house-iv/) (LeetCode 3429, Medium): walk inward from both ends; the state is a pair of colors.
- [ ] [Paint Fence](https://leetcode.com/problems/paint-fence/) (LeetCode 276, Medium, Premium): the `same` and `diff` counters of section 5.
- [ ] [Minimum Swaps To Make Sequences Increasing](https://leetcode.com/problems/minimum-swaps-to-make-sequences-increasing/) (LeetCode 801, Hard): did you swap at this index or not?
- [ ] [Minimum Falling Path Sum II](https://leetcode.com/problems/minimum-falling-path-sum-ii/) (LeetCode 1289, Hard): smallest and second smallest of the row above.
- [ ] [Count Number of Special Subsequences](https://leetcode.com/problems/count-number-of-special-subsequences/) (LeetCode 1955, Hard): count subsequences that have reached 0, then 1, then 2.
- [ ] [Paint House III](https://leetcode.com/problems/paint-house-iii/) (LeetCode 1473, Hard): add the number of blocks to the state.
- [ ] [Painting a Grid With Three Different Colors](https://leetcode.com/problems/painting-a-grid-with-three-different-colors/) (LeetCode 1931, Hard): the state is one whole column.

## Interview questions

<details>
<summary><strong>Q1. How do you find the states for a new problem?</strong></summary>

I list the choices at one step. Then I ask what about the past changes which choices are legal, or what they earn. Each different answer is a state. If two histories in the same state could do different things next, I split the state.

</details>

<details>
<summary><strong>Q2. Why is it correct to keep only one value per state?</strong></summary>

Two histories in the same state have the same future moves, with the same gains. So whatever the worse one can do later, the better one can do too and stay ahead. The worse one can be dropped. If this is not true, the state is missing information.

</details>

<details>
<summary><strong>Q3. Can you add a fee, a cooldown and a limit of k trades together?</strong></summary>

Yes, because each rule is a separate change to the machine. The state becomes the number of trades used together with `free`, `hold` or `sold`. The fee goes on the sell arrow, and `sold` has no buy arrow. The cost is O(nk) time and O(k) space.

</details>

<details>
<summary><strong>Q4. What changes when you count ways instead of maximizing?</strong></summary>

I replace `max` with addition, start the start state at 1 and the others at 0, and apply the modulo after each addition. I also check that each valid object follows exactly one path. With `max`, two paths for one object do no harm. With addition, they give a wrong count.

</details>

<details>
<summary><strong>Q5. How do you recover the actual choices, not only the best value?</strong></summary>

For every step and state, I store which previous state gave the best value. At the end I start from the best legal end state and follow those links backwards. It costs O(n * S) extra space for S states, because keeping only the latest values is no longer enough.

</details>
