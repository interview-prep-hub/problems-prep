# Interactive Problems

> **Level:** Intermediate · **Priority:** T2 · **Time:** 150 min · **Read first:** [Binary search basics](../04-sorting-searching/06-binary-search-basics.md), [Big-O from zero](../00-start-here/03-big-o-from-zero.md) · **Next:** [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md)

In an interactive problem, the data is hidden. You learn about it only by asking questions, and you may ask only a limited number of them. This chapter teaches you how to count the questions you need, how to choose them, and how to test your solution on your own computer.

## Quick revision

- **Interactive problem:** you cannot read the data. You call a function (an **API**), and the cost that matters is the **number of calls**.
- The thing that answers your calls is the **oracle** or **judge**. One call is one **query**.
- First count three things: how many **candidates** (possible answers) exist, how many different replies a query has, and how many queries you may use.
- With q yes/no queries you can tell apart at most `2^q` candidates.
- Replies look like `false ... false true ... true`: **binary search** for the first `true`.
- For "higher, lower or correct", q guesses are enough exactly when `n <= 2^q - 1`.
- Write the middle as `low + (high - low) / 2`, so that it cannot overflow.
- **Candidate elimination:** each query removes one candidate, so `n - 1` queries leave one.
- If the answer may not exist, **verify** the last candidate.
- **Celebrity:** if `knows(a, b)` is true, `a` is out. If it is false, `b` is out.
- **Consistency filtering:** after a reply, keep only the candidates that would give the same reply.
- **Minimax:** choose the query whose worst reply leaves the fewest candidates.
- **Hidden grid:** DFS on your own coordinates, and step back with the old heading.
- Test with a **mock** (your own fake judge). It counts the calls and fails when you pass the limit.
- In contest-style judges, **flush** after every question, and stop at once on an error reply.

## How to recognize it

If the first answer is yes, the problem is interactive. If the other three are also yes, you can solve it by shrinking a set of candidates. If not, see [section 8](#8-other-shapes-you-may-meet).

1. Is some data **hidden**, so that you learn about it only through a function or a printed question?
2. Is there a **limit** on the calls, or does the problem ask you to use as few as possible?
3. Can you list the **candidates**, meaning every answer that is still possible?
4. Does each reply **rule out** some candidates?

Then look at **what one reply tells you**, using the signal table below. "The target is on this side" means binary search. "One of these two is out" means elimination. A bare score means filtering and minimax.

### Read the query limit

The limit is the strongest clue. Compare it with the input size.

| Size and limit | What it suggests |
|---|---|
| `n` up to about 2 billion, limit about 31 | Halve the candidates with every query: `2^31` is about 2.1 billion |
| `n` people or items, limit about `2n` or `3n` | A linear pass where each query removes one candidate, then a check |
| A `100 x 100` matrix with sorted rows, limit 1000 | Not all 10,000 cells. Binary search each row, or walk a staircase |
| About 100 candidates, 10 to 30 guesses, the reply is a score | Filter the candidates and choose each guess with care |

### Signal table

| Words in the problem | What they tell you |
|---|---|
| "you are given a helper function", "you cannot access the array directly" | Interactive: count your calls |
| "find the first bad version" | The replies go from false to true once: binary search |
| "I pick a number", "higher or lower" | Binary search with three possible replies |
| "sorted array of unknown size", "you may only call get(i)" | Double an upper bound first, then binary search ([other searches](../04-sorting-searching/08-other-searches.md)) |
| "does a know b", "compare two items", "the one that everyone ..." | Candidate elimination |
| "or report that there is none" | Verify the survivor before you return it |
| "returns the number of exact matches" | Consistency filtering and minimax |
| "at most 3 * n calls" | A constant number of linear passes, not all pairs |
| "you do not know the grid", "you control a robot" | Explore with DFS, and undo each move on the way back |
| "you can only read using read4" | Buffer the characters that you have not handed out yet |
| "this is an interactive problem", "flush the output" | Contest style: print, flush, read |

### Not this pattern if

| You see | Use instead | Why |
|---|---|---|
| You get the whole sorted array and search it | [Binary search basics](../04-sorting-searching/06-binary-search-basics.md) | The method is the same, but nothing is hidden and no call limit exists |
| **You** write the yes/no check, such as "can we ship in d days?" | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | There is no judge. The cost is the running time of your check |
| "Who trusts whom" is given as a list of pairs | Count the degrees ([graphs from zero](../08-graphs/01-graph-from-zero.md)) | All facts are given, so there are no questions to save |
| "the minimum money that **guarantees** a win" | [Interval DP](../09-dynamic-programming/09-interval-dp.md) | You compute the cost of the best strategy. You do not play it against a judge |
| Two players take turns, and you must say who wins | [Game theory](../11-math-geometry-games/08-game-theory.md) | The other side is a player with a goal, not an oracle about hidden data |

## 1. The idea in plain English

Think of the game "twenty questions". A friend thinks of something. You cannot look inside their head. You can only ask yes/no questions, and you have a limited number. A good player asks "is it alive?" first, not "is it my left shoe?". The first question removes about half of the possibilities. The second usually removes only one.

Here is a tiny version. A friend picks a number from 1 to 8. You may ask "is it at most x?". The secret is 6.

| Question | Candidates before | Reply | Candidates after |
|---|---|---|---|
| Is it at most 4? | 1 to 8 | no | 5 to 8 |
| Is it at most 6? | 5 to 8 | yes | 5, 6 |
| Is it at most 5? | 5, 6 | no | 6 |

Three questions are enough for any secret from 1 to 8. Asking "is it 1? is it 2?" can take 7 questions.

The words used in this chapter:

| Word | Meaning |
|---|---|
| **Query** | One question: one call of the API |
| **Oracle** or **judge** | The code that knows the hidden data and replies |
| **Candidate** | An answer that agrees with every reply so far |
| **Query limit** or **budget** | The largest number of queries you may use |
| **Worst case** | The hidden data that forces your method to use the most queries |

## 2. Count the questions first

Before you design anything, check what is possible.

**Yes/no queries.** One query has 2 possible replies. So q queries have at most `2^q` different reply sequences. A program with no randomness gives the same output for the same replies. So it can end with at most `2^q` different answers.

| Queries q | Most candidates that can be told apart (`2^q`) |
|---|---|
| 3 | 8 |
| 10 | 1,024 |
| 20 | about 1 million |
| 31 | about 2.1 billion |

So for n candidates you need at least `ceil(log2 n)` yes/no queries in the worst case. (`ceil` means round up.)

**"Higher, lower or correct".** Sometimes one of your guesses must **be** the secret. Then q guesses are enough exactly when `n <= 2^q - 1`. Both directions:

- **Enough:** with 1 guess you can handle 1 number. With q guesses, take `2^q - 1` numbers and guess the middle one. Each side has `2^(q-1) - 1` numbers, which the other `q - 1` guesses can handle. A smaller n is only easier.
- **Needed:** let `f(q)` be the most numbers that q guesses can handle. The first guess is one number. Each side of it can hold at most `f(q - 1)` numbers. So `f(q) <= 2 * f(q - 1) + 1`. With `f(0) = 0`, this gives `f(q) <= 2^q - 1`.

So 3 yes/no questions cover 8 numbers, but 3 guesses cover only 7. The difference is that a yes/no method can name the answer at the end without asking about it.

**More replies can help.** With 3 replies the bound is `3^q`. Guessing stays below it, because "correct" leaves nothing to split.

## 3. Binary search through an oracle

Imagine a pile of product versions, numbered 1 to 8. One version introduced a bug, and every later version has it too. You cannot read the code. You can only call `isBad(v)`.

```text
version    1  2  3  4  5  6  7  8
isBad(v)   F  F  F  F  F  T  T  T      (F = false, T = true)
                          ^ first true
```

The replies change from false to true and never change back. Such a function is called **monotonic** (all false or all true also count). Because of this shape, one reply tells you about many versions:

- `isBad(mid)` is **true**: the first bad version is `mid` or earlier.
- `isBad(mid)` is **false**: every version up to `mid` is good, so the answer is later.

The positions run from `low` to `high` (here 1 to 8). The search keeps `left` and `right`, and the answer is always in `[left, right]`. The extra position `high + 1` means "no true at all".

| Call | left | right | mid | isBad(mid) | New range |
|---|---|---|---|---|---|
| 1 | 1 | 9 | 5 | false | 6 to 9 |
| 2 | 6 | 9 | 7 | true | 6 to 7 |
| 3 | 6 | 7 | 6 | true | 6 to 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// isTrue must look like false ... false true ... true on [low, high].
// Returns the first true position, or high + 1 if there is none. Needs low <= high + 1.
long long firstTrue(int low, int high, const function<bool(int)>& isTrue) {
    long long left = low, right = (long long)high + 1;  // long long: high may be INT_MAX
    while (left < right) {
        long long mid = left + (right - left) / 2;      // always <= high
        if (isTrue((int)mid)) right = mid;              // mid itself may be the first true
        else left = mid + 1;                            // mid and all before it are false
    }
    return left;
}

int main() {
    int calls = 0;
    auto isBad = [&](int version) {
        calls++;
        return version >= 6;
    };
    assert(firstTrue(1, 8, isBad) == 6);
    assert(calls == 3);  // as in the table
    assert(firstTrue(1, 5, isBad) == 6);  // no true: returns high + 1
    auto never = [](int) { return false; };
    assert(firstTrue(1, INT_MAX, never) == INT_MAX + 1LL);  // no overflow
    cout << "All tests passed\n";
}
```

For `m` positions there are `m + 1` possible answers, counting "none". The loop uses at most `ceil(log2(m + 1))` calls.

Most "search through an API" problems differ only in how you build the yes/no function:

| Problem shape | `isTrue(x)` | Note |
|---|---|---|
| First Bad Version | `isBadVersion(x)` | Solved in [binary search basics](../04-sorting-searching/06-binary-search-basics.md) |
| Guess Number Higher or Lower | `guess(x) <= 0` | `guess` replies -1 when x is **higher** than the pick. Solved in the same chapter |
| Hidden sorted array, find the first value `>= target` | `get(x) >= target` | If the size is unknown, double an upper bound first |
| Hidden mountain array (strictly up, then strictly down), find the top | `get(x) > get(x + 1)` | Search x from 0 to size - 2. Each step costs 2 calls |

The mountain array is not sorted, but the **question** "does it go down here?" is false on the way up and true on the way down.

## 4. Candidate elimination

Think of a knockout tournament. Each match removes one player. With 8 players, 7 matches leave one.

**Candidate elimination** works the same way. You find a question about two candidates whose reply always proves that one of them cannot be the answer.

Example: the values `[4, 9, 2, 7]` are hidden, and you may only ask "is item i smaller than item j?". Find the largest.

```text
                                   candidate
start                              item 0 (value 4)
item 0 smaller than item 1?  yes   item 1 (value 9)    item 0 is out
item 1 smaller than item 2?  no    item 1              item 2 is out
item 1 smaller than item 3?  no    item 1              item 3 is out
```

Three questions for four items.

In code, you keep one candidate and let each other item challenge it. This is the loop for the [celebrity problem](#p2-find-the-celebrity-leetcode-277-medium-premium):

```cpp snippet
int candidate = 0;
for (int other = 1; other < n; other++) {
    if (knows(candidate, other)) candidate = other;
}
```

It uses `n - 1` queries and O(1) memory. The survivor is the only item that was **not** ruled out. That does not prove that it is a correct answer:

- If the problem promises that an answer exists (a largest item always exists), the survivor is the answer.
- If there may be **no** answer (a celebrity may not exist), you must spend more queries to verify the survivor.

## 5. Minimax: guard against the worst reply

Sometimes no query is clearly right. Then compare them by their **worst case**. For each possible query:

1. Split the candidates into groups, one group for each possible reply.
2. Take the size of the largest group. The judge may give you that reply.
3. Pick the query whose largest group is the **smallest**.

This rule is called **minimax**: make the maximum as small as possible. After the real reply, keep only its group. That step is **consistency filtering**.

Example: there are 9 balls, and one is heavier. A balance scale compares two sides and replies "left is heavier", "right is heavier" or "equal". You put k balls on each side. How large should k be?

| k per side | Heavy ball is left | Heavy ball is right | Equal (it is not on the scale) | Largest group |
|---|---|---|---|---|
| 1 | 1 | 1 | 7 | 7 |
| 2 | 2 | 2 | 5 | 5 |
| 3 | 3 | 3 | 3 | **3** |
| 4 | 4 | 4 | 1 | 4 |

Weigh 3 against 3. In the worst case 3 balls remain, and one more weighing (1 against 1) finds the heavy one. Two weighings are also necessary, because one weighing has only 3 replies for 9 candidates.

The same rule explains binary search. With 7 numbers and replies "lower, correct, higher", guessing g leaves groups of `g - 1`, 1 and `7 - g`:

| Guess | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Largest group | 6 | 5 | 4 | **3** | 4 | 5 | 6 |

The middle wins. [P3](#p3-guess-the-word-leetcode-843-hard) turns this rule into code.

This rule looks only **one step ahead**. In general it does not promise the fewest queries over the whole game. Finding the truly best strategy means searching all possible futures, which is usually too slow.

## 6. Testing with a mock

On your computer the judge's API does not exist. So you write a **mock**: a small fake judge with the same names and signatures. A good mock does four things:

1. It stores a hidden answer that **you** choose.
2. It **counts** every call.
3. It **fails loudly** when you pass the limit or send an illegal query.
4. It records whether you really finished, when the problem requires it.

How you connect the mock depends on the signature that the problem gives:

| The problem gives you | Your mock is |
|---|---|
| A global function, such as `bool knows(int a, int b)` | A global function that reads test data stored outside your class |
| An object, such as `Master& master` | A class with the same name and methods |
| Nothing, because you design the interface | A `function<...>` parameter, so that a lambda works |

Then test in three ways:

- **Every hidden answer**, for all small sizes. This is cheap and finds off-by-one errors.
- **Random inputs** with a fixed seed, compared with a brute force that is allowed to read the data.
- **An adversary**: a mock that does not choose the secret in advance. It always gives the reply that keeps more candidates. This is fair, because some secret always agrees with all its replies.

Here an adversary plays against binary search and against a one-by-one scan.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// The secret is in 1..n, but this judge decides it as late as possible.
class AdversaryOracle {
    int low, high;  // secrets that agree with every reply so far

public:
    int calls = 0;
    explicit AdversaryOracle(int n) : low(1), high(n) {}

    bool isAtMost(int x) {  // "is the secret <= x?"
        calls++;
        int yesCount = max(0, min(x, high) - low + 1);
        int noCount = (high - low + 1) - yesCount;
        if (yesCount >= noCount) {
            high = min(high, x);
            return true;
        }
        low = max(low, x + 1);
        return false;
    }

    // True only if one secret is left and the solver named it.
    bool accepts(int answer) const { return low == high && answer == low; }
};

int binarySolver(int n, AdversaryOracle& oracle) {
    int low = 1, high = n;
    while (low < high) {
        int mid = low + (high - low) / 2;
        if (oracle.isAtMost(mid)) high = mid;
        else low = mid + 1;
    }
    return low;
}

int scanSolver(int n, AdversaryOracle& oracle) {
    for (int x = 1; x < n; x++) {
        if (oracle.isAtMost(x)) return x;
    }
    return n;
}

int main() {
    AdversaryOracle first(100);
    assert(first.accepts(binarySolver(100, first)));
    assert(first.calls == 7);  // 100 -> 50 -> 25 -> 13 -> 7 -> 4 -> 2 -> 1

    AdversaryOracle second(100);
    assert(second.accepts(scanSolver(100, second)));
    assert(second.calls == 99);

    AdversaryOracle single(1);
    assert(single.accepts(binarySolver(1, single)));
    assert(single.calls == 0);
    cout << "All tests passed\n";
}
```

## 7. Contest-style interactive judges

On some contest sites and online assessments there is no function to call. Your program and the judge talk through text. You **print** a question, then **read** the reply. In this made-up protocol, `? x` asks "is the secret at least x?", the reply is 1 (yes) or 0 (no), and `-1` means you broke a rule.

```text
your program prints      judge replies
? 5                      1
? 7                      0
? 6                      0
! 5                      (final answer, no reply)
```

The one new rule is **flushing**. Output is usually kept in a **buffer** (a waiting area in memory) and sent later. If your question stays in the buffer, the judge never sees it. The judge waits for you, and you wait for the judge. The verdict is often "idleness limit exceeded" or "time limit exceeded".

| You print with | Flush with |
|---|---|
| `cout` | `endl`, or `<< flush` |
| `printf` | `fflush(stdout)` after it |

Other rules that save submissions:

- Print debug text to `cerr`, never to `cout`. The judge reads everything on `cout`.
- If the reply is the error value (often `-1`) or the input ends, **return at once**. Reading on gives garbage replies.

Write the logic with `istream&` and `ostream&` parameters. Then you can test it with strings.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Finds a secret in 1..n. Returns false if the judge stopped the conversation.
bool solve(long long n, istream& in, ostream& out) {
    long long low = 1, high = n;
    while (low < high) {
        long long mid = low + (high - low + 1) / 2;  // round up, so that low = mid makes progress
        out << "? " << mid << endl;                  // endl sends the line now
        int reply;
        if (!(in >> reply) || reply == -1) return false;
        if (reply == 1) low = mid;
        else high = mid - 1;
    }
    out << "! " << low << endl;
    return true;
}

// Plays a prepared list of replies, and returns everything the program printed.
string transcript(long long n, const string& replies, bool expectedResult) {
    istringstream in(replies);
    ostringstream out;
    assert(solve(n, in, out) == expectedResult);
    return out.str();
}

int main() {
    assert(transcript(8, "1 0 0", true) == "? 5\n? 7\n? 6\n! 5\n");
    assert(transcript(1, "", true) == "! 1\n");            // nothing to ask
    assert(transcript(8, "1 -1", false) == "? 5\n? 7\n");  // error reply: stop
    assert(transcript(8, "", false) == "? 5\n");           // input ended: stop
    cout << "All tests passed\n";
}
```

In the real submission, `main` reads `n` and calls `solve(n, cin, cout)`.

## 8. Other shapes you may meet

**Reading through a small window.** `read4(buf4)` copies up to 4 next characters of a file (fewer at the end), and returns how many. You must build `read(buf, n)`. The catch comes when `read` is called many times: `read4` may give you more than you need, and you cannot give it back. Keep the extra characters.

```text
file = "abcdefg"
read(3)   read4 gives "abcd"   return "abc"   keep "d"
read(3)   read4 gives "efg"    return "def"   keep "g"
read(3)   read4 gives nothing  return "g"     keep nothing
```

**Walking a staircase.** Each row of a hidden matrix holds 0s, then 1s. Find the leftmost column that has a 1, or -1. Start at the top right. On a 1, step left. On a 0, step down.

```text
        col 0  1  2  3
row 0       0  0  0  1      read (0,3)=1, left.  (0,2)=0, down
row 1       0  1  1  1      read (1,2)=1, left.  (1,1)=1, left.  (1,0)=0, down
row 2       0  0  1  1      read (2,0)=0, down.  Off the matrix. Answer: column 1
```

It reads at most `rows + cols - 1` cells, because every read except the last moves one step left or down.

**Exploring a hidden grid.** You control a robot and cannot see the map. Call your start `(0, 0)` and use DFS (go deep, then come back). After each branch, move the robot **back**, so that it stands where your code thinks it stands ([P4](#p4-robot-room-cleaner-leetcode-489-hard-premium)). For a shortest path, build the map with DFS, then run BFS (search level by level) on it. See [grid graphs](../08-graphs/03-grid-graphs.md).

## 9. Solved problems

### P1. Find a hidden number with a limited number of queries (Classic, Easy)

**Problem:** A secret integer lies in `1..n`, where `1 <= n <= 2^31 - 1`. You may call `isAtMost(x)`, which tells whether `secret <= x`, at most `ceil(log2 n)` times. Return the secret.

**Example:** `n = 10`, secret `7`. You get 4 queries, and the answer is `7`.

**Pattern:** Interactive problem, Binary search on index

**How to recognize it:** The value is hidden behind a function. The replies are false below the secret and true from the secret upward. The limit is about `log2 n`.

**Brute force:** Ask `isAtMost(1)`, `isAtMost(2)` and so on. That can take `n - 1` queries.

**Key idea:** Each query cuts the candidates into two halves. With `m` candidates, the larger half has `ceil(m / 2)`. So after q queries at most `ceil(n / 2^q)` remain, and this is 1 once `2^q >= n`.

**Dry run:**

| Query | Candidates | x | secret <= x? | Left |
|---|---|---|---|---|
| 1 | 1 to 10 | 5 | no | 6 to 10 |
| 2 | 6 to 10 | 8 | yes | 6 to 8 |
| 3 | 6 to 8 | 7 | yes | 6, 7 |
| 4 | 6, 7 | 6 | no | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Mock judge: it knows the secret, counts the calls and enforces the limit.
class NumberOracle {
    int secret, limit;

public:
    int calls = 0;
    NumberOracle(int secretValue, int callLimit) : secret(secretValue), limit(callLimit) {}
    bool isAtMost(int x) {
        calls++;
        assert(calls <= limit);  // a real judge would reject the solution here
        return secret <= x;
    }
};

// The smallest q with 2^q >= n.
int queryLimit(int n) {
    int q = 0;
    for (long long reach = 1; reach < n; reach *= 2) q++;
    return q;
}

int findSecret(int n, NumberOracle& oracle) {
    int low = 1, high = n;  // the secret is always in [low, high]
    while (low < high) {    // one candidate left means no more questions
        int mid = low + (high - low) / 2;
        if (oracle.isAtMost(mid)) high = mid;
        else low = mid + 1;
    }
    return low;
}

int main() {
    NumberOracle example(7, queryLimit(10));
    assert(findSecret(10, example) == 7 && example.calls == 4);

    NumberOracle single(1, queryLimit(1));  // limit 0
    assert(findSecret(1, single) == 1 && single.calls == 0);

    NumberOracle smallest(1, queryLimit(INT_MAX));
    assert(findSecret(INT_MAX, smallest) == 1 && smallest.calls == 31);
    NumberOracle largest(INT_MAX, queryLimit(INT_MAX));  // (low + high) / 2 would overflow
    assert(findSecret(INT_MAX, largest) == INT_MAX && largest.calls == 30);

    for (int n = 1; n <= 200; n++) {  // every secret of every small size
        for (int secret = 1; secret <= n; secret++) {
            NumberOracle oracle(secret, queryLimit(n));
            assert(findSecret(n, oracle) == secret);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) queries and time, because each query halves the range. O(1) space.

**Edge cases:** `n = 1`; the secret at either end; `n` close to `INT_MAX`.

**Follow-up:** "One reply, at most, may be a lie." Ask each question twice. If the two replies differ, one of them was the lie, so a third reply to the same question is true. This costs at most `2 * ceil(log2 n) + 1` queries.

### P2. Find the Celebrity ([LeetCode 277](https://leetcode.com/problems/find-the-celebrity/), Medium, Premium)

**Problem:** There are `n` people, labeled `0` to `n - 1` (`2 <= n <= 100`). A **celebrity** is known by everyone else and knows nobody else. Using only `knows(a, b)`, return the celebrity, or `-1` if there is none. The follow-up asks for at most `3 * n` calls.

**Example:** `n = 4`. Person 0 knows 1 and 2. Person 1 knows 2. Person 2 knows nobody. Person 3 knows 0 and 2. The answer is `2`.

**Pattern:** Interactive problem, Candidate elimination

**How to recognize it:** The relations are hidden behind `knows`. The target is the one item with a "beats everyone" property. One reply always rules out one of the two people. The limit `3n` is far below the `n * (n - 1)` possible questions.

**Brute force:** For every person, ask both directions with every other person. That is up to about `2 * n^2` calls: far more than `3n`.

**Key idea:** Ask `knows(a, b)` once:

- **Yes:** `a` knows someone, so `a` is not the celebrity.
- **No:** someone does not know `b`, so `b` is not the celebrity.

Keep one candidate and compare it with each other person. A celebrity can never be ruled out, because each rule above is a proof. So **if** a celebrity exists, it is the survivor. The survivor may still be an ordinary person when no celebrity exists, so check it against everyone.

**Dry run:** first the elimination pass.

| Call | Question | Reply | Ruled out | Candidate after |
|---|---|---|---|---|
| 1 | `knows(0, 1)` | yes | 0 | 1 |
| 2 | `knows(1, 2)` | yes | 1 | 2 |
| 3 | `knows(2, 3)` | no | 3 | 2 |

Then verify candidate 2. A good result is "no" in column two and "yes" in column three.

| Other person i | `knows(2, i)` | `knows(i, 2)` |
|---|---|---|
| 0 | no | yes |
| 1 | no | yes |
| 3 | no | yes |

All checks pass after 3 + 6 = 9 calls, so the answer is 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Mock of the judge. On LeetCode, knows() already exists: paste only the class.
vector<vector<int>> party;  // party[a][b] == 1 means a knows b
int knowsCalls = 0;
bool knows(int a, int b) {
    knowsCalls++;
    return party[a][b] == 1;
}

class Solution {
public:
    int findCelebrity(int n) {
        int candidate = 0;
        for (int other = 1; other < n; other++) {
            if (knows(candidate, other)) candidate = other;  // the old candidate knows someone
            // else: other is unknown to someone, so other is out
        }
        for (int other = 0; other < n; other++) {
            if (other == candidate) continue;
            if (knows(candidate, other) || !knows(other, candidate)) return -1;
        }
        return candidate;
    }
};

int solveParty(const vector<vector<int>>& relations) {
    party = relations;
    knowsCalls = 0;
    int n = (int)relations.size();
    int answer = Solution().findCelebrity(n);
    assert(knowsCalls <= 3 * n);
    return answer;
}

// Brute force that reads the matrix directly. Only a test may do this.
int bruteForce(const vector<vector<int>>& relations) {
    int n = (int)relations.size();
    for (int person = 0; person < n; person++) {
        bool good = true;
        for (int other = 0; other < n; other++) {
            if (other != person && (relations[person][other] || !relations[other][person])) good = false;
        }
        if (good) return person;
    }
    return -1;
}

int main() {
    assert(solveParty({{1, 1, 1, 0}, {0, 1, 1, 0}, {0, 0, 1, 0}, {1, 0, 1, 1}}) == 2);
    assert(knowsCalls == 9);
    assert(solveParty({{1, 0}, {1, 1}}) == 0);                     // smallest party
    assert(solveParty({{1, 0, 1}, {1, 1, 0}, {0, 1, 1}}) == -1);   // a circle
    assert(solveParty({{1, 0, 0}, {0, 1, 0}, {0, 0, 1}}) == -1);   // survivor 0 is unknown to others

    mt19937 random(277);
    for (int round = 0; round < 3000; round++) {
        int n = 2 + (int)(random() % 6);
        vector<vector<int>> relations(n, vector<int>(n, 1));
        for (auto& row : relations)
            for (int& cell : row) cell = (int)(random() % 2);
        if (round % 2 == 0) {  // plant a celebrity in half of the tests
            int star = (int)(random() % n);
            for (int i = 0; i < n; i++) {
                relations[star][i] = 0;
                relations[i][star] = 1;
            }
        }
        for (int i = 0; i < n; i++) relations[i][i] = 1;
        assert(solveParty(relations) == bruteForce(relations));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** at most `(n - 1) + 2 * (n - 1) = 3n - 3` calls. O(n) time and O(1) space in the solution.

**Edge cases:** no celebrity; the celebrity is person 0 or person `n - 1`; nobody knows anybody.

**Follow-up:** "Can there be two celebrities?" No. The first would have to know the second, because everyone knows a celebrity. But the first knows nobody. "Can you save calls?" Yes. In the first pass, every `knows(c, i)` with `i > c`, where `c` is the final candidate, replied no. Do not ask those again.

### P3. Guess the Word ([LeetCode 843](https://leetcode.com/problems/guess-the-word/), Hard)

**Problem:** `words` holds up to 100 different 6-letter lowercase words, and one is secret. `master.guess(word)` returns how many positions match the secret exactly, or `-1` for a word outside the list. You must guess the secret itself within the allowed number of guesses (10 to 30, depending on the test).

**Example:** `words = ["aaaaaa", "aaaabb", "aaaacc", "aabbaa", "aabbbb", "bbaaaa"]`, secret `"aaaacc"`. The method below finds it in 3 guesses.

**Pattern:** Interactive problem, Candidate elimination

**How to recognize it:** The secret is hidden, the guesses are limited, and the reply is a **score**. A score gives no "higher or lower", so binary search has nothing to work with. But there are few candidates, and you can compute the score between any two of them yourself.

**Brute force:** Guess the words one by one. With 100 words that can take 100 guesses, far more than the limit.

**Key idea:** Two ideas work together.

1. **Filter.** If `guess(g)` returns k, the secret matches `g` in exactly k positions. So remove every word that does not match `g` in exactly k positions. The secret is never removed.
2. **Minimax.** For each possible guess, group the other candidates by their match count with it. Guess the word whose largest group is smallest.

**Dry run:** round 1. Each cell counts the other candidates that give that score.

| Guess | score 0 | score 2 | score 4 | Largest group |
|---|---|---|---|---|
| `aaaaaa` | 0 | 1 | 4 | 4 |
| `aaaabb` | 0 | 2 | 3 | 3 |
| `aaaacc` | 0 | 3 | 2 | 3 |
| `aabbaa` | 0 | 3 | 2 | 3 |
| `aabbbb` | 1 | 2 | 2 | **2** |
| `bbaaaa` | 1 | 3 | 1 | 3 |

(Scores 1, 3 and 5 do not occur here.)

| Round | Candidates | Guess | Reply | Candidates kept |
|---|---|---|---|---|
| 1 | all 6 | `aabbbb` | 2 | `aaaaaa`, `aaaacc` |
| 2 | `aaaaaa`, `aaaacc` | `aaaaaa` (a tie, take the first) | 4 | `aaaacc` |
| 3 | `aaaacc` | `aaaacc` | 6 | found |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Mock of the judge's object. LeetCode provides its own Master.
class Master {
    string secret;
    set<string> allowed;

public:
    int calls = 0;
    bool found = false;
    Master(const string& secretWord, const vector<string>& words)
        : secret(secretWord), allowed(words.begin(), words.end()) {}
    int guess(string word) {
        calls++;
        if (!allowed.count(word)) return -1;
        int same = 0;
        for (int i = 0; i < 6; i++) same += word[i] == secret[i];
        if (same == 6) found = true;
        return same;
    }
};

class Solution {
public:
    void findSecretWord(vector<string>& words, Master& master) {
        vector<string> candidates = words;
        while (!candidates.empty()) {
            string chosen = bestGuess(candidates);
            int score = master.guess(chosen);
            if (score == 6) return;
            vector<string> kept;  // words that would have given the same reply
            for (const string& word : candidates) {
                if (matches(chosen, word) == score) kept.push_back(word);
            }
            candidates = kept;  // chosen scores 6 against itself, so it is gone
        }
    }

private:
    static int matches(const string& a, const string& b) {
        int same = 0;
        for (int i = 0; i < 6; i++) same += a[i] == b[i];
        return same;
    }

    // The candidate whose largest reply group is smallest.
    static string bestGuess(const vector<string>& candidates) {
        string best;
        int bestLargest = INT_MAX;
        for (const string& option : candidates) {
            array<int, 7> groupSize{};
            for (const string& word : candidates) groupSize[matches(option, word)]++;
            // index 6 is the option itself: that reply ends the game
            int largest = *max_element(groupSize.begin(), groupSize.begin() + 6);
            if (largest < bestLargest) {
                bestLargest = largest;
                best = option;
            }
        }
        return best;
    }
};

// Runs one game and returns the number of guesses used.
int play(vector<string> words, const string& secret) {
    Master master(secret, words);
    Solution().findSecretWord(words, master);
    assert(master.found);
    return master.calls;
}

int main() {
    vector<string> words = {"aaaaaa", "aaaabb", "aaaacc", "aabbaa", "aabbbb", "bbaaaa"};
    assert(play(words, "aaaacc") == 3);
    assert(play({"acckzz", "ccbazz", "eiowzz", "abcczz"}, "acckzz") == 1);  // largest group 1
    assert(play({"hamada"}, "hamada") == 1);                                // one word

    vector<string> unrelated;  // no two share a position: each miss removes one word only
    for (char c = 'a'; c <= 'z'; c++) unrelated.push_back(string(6, c));
    assert(play(unrelated, "zzzzzz") == 26);

    cout << "All tests passed\n";
}
```

**Complexity:** with `m` words of length `L = 6` and `g <= m` guesses, choosing one guess compares every pair of candidates: O(m^2 * L). The total is O(g * m^2 * L) time and O(m * L) space.

**Edge cases:** one word; words that share no positions.

In the `unrelated` test, a wrong guess removes only itself, so any strategy needs 26 guesses for some secret. **No strategy can promise 10 guesses for every list.** The problem says that its tests can be passed with a reasonable strategy.

**Follow-up:** "May you guess a word that is no longer a candidate?" Yes, any word in the list. It cannot win now, but it may split the candidates better. Then compute the groups over the candidates for every word in the list.

### P4. Robot Room Cleaner ([LeetCode 489](https://leetcode.com/problems/robot-room-cleaner/), Hard, Premium)

**Problem:** A robot is in a hidden grid of at most `100 x 200` cells, each empty or a wall. Clean every empty cell (all are reachable) with `move()` (one step ahead and `true`, or `false` and no step at a wall or border), `turnLeft()`, `turnRight()` (90 degrees) and `clean()`. It starts on an empty cell, facing up.

**Example:** `room = [[1,1],[0,1]]` (1 is empty), start at row 1, column 1. The robot must clean all 3 empty cells.

**Pattern:** Interactive problem, Grid DFS or BFS

**How to recognize it:** You get no grid, size or position, yet you must reach **every** empty cell. Only `move()` replies: wall or not. This is the hidden grid of [section 8](#8-other-shapes-you-may-meet): you discover a map, not one secret.

**Brute force:** Backtrack, but avoid only the cells on the **current path**. This tries every such path: exponentially many in an open room (O(3^k) calls for k empty cells).

**Key idea:**

- **Make your own map.** Call the start `(0, 0)` and the first heading "up". Track your **heading** (where the robot faces), and never walk into a visited cell.
- **Keep one promise:** exploring a cell leaves the robot on it, with the same heading (four right turns). So the caller still knows where the robot is.
- **Step back** after exploring a neighbor: turn twice, move (that cell is open, you came from it), turn twice.

No empty cell is missed. Suppose one is. On a path from the start to it, some cleaned cell A is next to a missed cell B. But A tried all four sides. So B was visited before, or `move()` explored it: B was cleaned, a contradiction.

**Dry run:** positions are `(row, col)` on your own map. Start `(0, 0)` is the bottom right of the example.

| At | Directions tried, in order | `move()` calls | Then |
|---|---|---|---|
| `(0,0)` | up | true | explore `(-1,0)` |
| `(-1,0)` | up, right | false, false | |
| `(-1,0)` | down (visited), left | true | explore `(-1,-1)` |
| `(-1,-1)` | left, up, right (visited), down | false, false, false | step back: true |
| `(-1,0)` | no direction left | | step back: true |
| `(0,0)` | right, down, left | false, false, false | done |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Mock of the judge's robot. On LeetCode, paste only class Solution.
class Robot {
    vector<vector<int>> room;
    int row, col, facing = 0;  // 0 up, 1 right, 2 down, 3 left

    bool isOpen(int r, int c) const {
        return r >= 0 && c >= 0 && r < (int)room.size() && c < (int)room[0].size() && room[r][c];
    }
    bool isMissed(int r, int c) const { return isOpen(r, c) && !cleaned.count({r, c}); }

public:
    set<pair<int, int>> cleaned;
    int moves = 0;
    Robot(const vector<vector<int>>& grid, int r, int c) : room(grid), row(r), col(c) {}
    bool move() {
        moves++;
        int r = row + (facing == 2) - (facing == 0), c = col + (facing == 1) - (facing == 3);
        if (!isOpen(r, c)) return false;
        row = r, col = c;
        return true;
    }
    void turnLeft() { facing = (facing + 3) % 4; }
    void turnRight() { facing = (facing + 1) % 4; }
    void clean() { cleaned.insert({row, col}); }
    bool isAt(int r, int c) const { return row == r && col == c && facing == 0; }
    bool allCleaned() const {  // reads the room: only a test may do this
        for (auto [r, c] : cleaned)
            if (isMissed(r - 1, c) || isMissed(r + 1, c) || isMissed(r, c - 1) || isMissed(r, c + 1))
                return false;
        return true;
    }
};

class Solution {
public:
    void cleanRoom(Robot& robot) {
        set<pair<int, int>> visited;
        explore(robot, 0, 0, 0, visited);
    }

private:
    // The robot is on (row, col) of our map with this heading, and is left the same way.
    static void explore(Robot& robot, int row, int col, int facing, set<pair<int, int>>& visited) {
        // 0 up, 1 right, 2 down, 3 left
        static const int rowStep[4] = {-1, 0, 1, 0}, colStep[4] = {0, 1, 0, -1};
        visited.insert({row, col});
        robot.clean();
        for (int side = 0; side < 4; side++) {
            int nextRow = row + rowStep[facing], nextCol = col + colStep[facing];
            if (!visited.count({nextRow, nextCol}) && robot.move()) {
                explore(robot, nextRow, nextCol, facing, visited);
                stepBack(robot);
            }
            robot.turnRight();
            facing = (facing + 1) % 4;  // our copy must follow the real heading
        }
    }

    static void stepBack(Robot& robot) {  // one cell backward, same heading afterwards
        robot.turnRight();
        robot.turnRight();
        robot.move();
        robot.turnRight();
        robot.turnRight();
    }
};

// Cleans one room, checks the result, and returns the number of move() calls.
int run(const vector<vector<int>>& room, int row, int col, int emptyCells) {
    Robot robot(room, row, col);
    Solution().cleanRoom(robot);
    assert((int)robot.cleaned.size() == emptyCells && robot.allCleaned());
    assert(robot.isAt(row, col));  // back home, facing up
    assert(robot.moves <= 4 * emptyCells);
    return robot.moves;
}

int main() {
    assert(run({{1, 1}, {0, 1}}, 1, 1, 3) == 12);  // the dry run
    assert(run({{1}}, 0, 0, 1) == 4);  // walls on all sides
    run({{1, 1, 1}, {1, 0, 1}, {1, 1, 1}}, 2, 1, 8);  // a loop around a wall
    run(vector<vector<int>>(50, vector<int>(100, 1)), 20, 7, 5000);  // a big open room
    cout << "All tests passed\n";
}
```

**Complexity:** let k be the number of empty cells. `move()` is called at most `4k` times, because each side of each cell is used at most once: as a try, or as the step back. There are fewer than `8k` turns. Time is O(k log k) because of the `set`. Space is O(k) for the set and the recursion stack.

**Edge cases:** a single cell; loops (`visited` stops them). The recursion can be k = 20,000 levels deep, which can overflow a small stack. Then keep the path in your own `vector`.

**Follow-up:** "What if the first heading is unknown?" Nothing changes. Your map is then only a rotated copy of the room.

## Common pitfalls

1. **Returning the survivor without a check.** `return candidate;` right after the elimination pass is wrong when no celebrity exists. Elimination only says that nobody **else** can be the answer. Verify in both directions.
2. **Overflow in the middle.** `(low + high) / 2` overflows when `n` is near `INT_MAX`. Use `low + (high - low) / 2`.
3. **Paying twice for one reply.** `if (guess(mid) == 0) ... else if (guess(mid) < 0)` makes two calls. Write `int reply = guess(mid);` once. If you may need the same position again, cache it (save it in a map).
4. **Reading the sign backwards.** In Guess Number, `-1` means that **your guess is higher** than the pick. Read the definition twice, and test both ends with your mock.
5. **A loop that stops making progress.** With `low = mid`, you must round the middle up: `mid = low + (high - low + 1) / 2`. Otherwise two candidates repeat the same query until you hit the limit.
6. **Filtering with the wrong test.** After a reply of k, keep the words with **exactly** k matches with the guess. "At least k" keeps words that cannot be the secret.

## Practice list

- [ ] [Guess Number Higher or Lower](https://leetcode.com/problems/guess-number-higher-or-lower/) (LeetCode 374, Easy): binary search with a three-way reply.
- [ ] [First Bad Version](https://leetcode.com/problems/first-bad-version/) (LeetCode 278, Easy): find the first true.
- [ ] [Read N Characters Given Read4](https://leetcode.com/problems/read-n-characters-given-read4/) (LeetCode 157, Easy, Premium): call `read4` in a loop, and copy no more than you still need.
- [ ] [Find the Town Judge](https://leetcode.com/problems/find-the-town-judge/) (LeetCode 997, Easy): the celebrity idea with all facts given, so count the degrees.
- [ ] [Peak Index in a Mountain Array](https://leetcode.com/problems/peak-index-in-a-mountain-array/) (LeetCode 852, Medium): ask "does it go down here?".
- [ ] [Find Positive Integer Solution for a Given Equation](https://leetcode.com/problems/find-positive-integer-solution-for-a-given-equation/) (LeetCode 1237, Medium): walk a staircase over a hidden increasing function.
- [ ] [Search in a Sorted Array of Unknown Size](https://leetcode.com/problems/search-in-a-sorted-array-of-unknown-size/) (LeetCode 702, Medium, Premium): double the upper bound, then binary search.
- [ ] [Leftmost Column with at Least a One](https://leetcode.com/problems/leftmost-column-with-at-least-a-one/) (LeetCode 1428, Medium, Premium): start at the top right and walk the staircase.
- [ ] [Find the Index of the Large Integer](https://leetcode.com/problems/find-the-index-of-the-large-integer/) (LeetCode 1533, Medium, Premium): compare two equal parts, and keep one of three parts.
- [ ] [Guess Number Higher or Lower II](https://leetcode.com/problems/guess-number-higher-or-lower-ii/) (LeetCode 375, Medium): minimax with costs, solved by interval DP.
- [ ] [Shortest Path in a Hidden Grid](https://leetcode.com/problems/shortest-path-in-a-hidden-grid/) (LeetCode 1778, Medium, Premium): map the grid with DFS and move back, then BFS on the map.
- [ ] [Find in Mountain Array](https://leetcode.com/problems/find-in-mountain-array/) (LeetCode 1095, Hard): find the top, then search the left side before the right, within the call limit.
- [ ] [Read N Characters Given read4 II - Call Multiple Times](https://leetcode.com/problems/read-n-characters-given-read4-ii-call-multiple-times/) (LeetCode 158, Hard, Premium): keep the leftover characters between calls.

## Interview questions

<details>
<summary><strong>Q1. Why can you not always finish with fewer than ceil(log2 n) yes/no queries?</strong></summary>

Each query has two replies, so q queries give at most `2^q` different reply sequences. My program must give n different answers for the n possible secrets. So `2^q` must be at least n. This is a worst-case bound: a lucky run can end sooner, if the method allows it.

</details>

<details>
<summary><strong>Q2. In the celebrity problem, why can you not lose the celebrity during elimination?</strong></summary>

I remove a person only with a proof. If `knows(a, b)` is true, `a` knows someone, so `a` is not the celebrity. If it is false, somebody does not know `b`. A real celebrity never matches either proof, so it survives, and a final check handles the case where there is none.

</details>

<details>
<summary><strong>Q3. Does your Guess the Word solution always finish within 10 guesses?</strong></summary>

No, and no solution can promise that for every list. If no two words share a letter in the same position, a wrong guess removes only one word. My method removes inconsistent words and picks the guess with the smallest largest group, which works well in practice. It looks one step ahead only.

</details>

<details>
<summary><strong>Q4. Your solution to a contest interactive problem hangs. What do you check first?</strong></summary>

I check that every question is flushed, because a buffered question never reaches the judge. Then I check that I read exactly what the judge sends. Last, every loop must make progress and exit on an error reply or at the end of input.

</details>
