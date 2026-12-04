# Backtracking: Constraint Search

> **Level:** Advanced · **Priority:** T1 · **Time:** 360 min · **Read first:** [Backtracking: subsets](02-backtracking-subsets.md), [Backtracking: permutations and combinations](03-backtracking-permutations-combinations.md) · **Next:** [Divide and conquer](05-divide-and-conquer.md)

Constraint search is backtracking with rules: place queens, fill a Sudoku, walk through a grid, cut a string. The skill is to notice a broken rule early, so that you never explore choices that cannot work.

## Quick revision

- **Backtracking** builds an answer one decision at a time. When a path fails, it undoes the last decision and tries the next one.
- The loop is always: **check** the choice, **make** it, **recurse**, **undo** it.
- A **constraint** is a rule the answer must obey. **Pruning** means cutting off a branch of the search without exploring it.
- **Check early.** Test a rule as soon as the decisions it needs are made, not at the end.
- **Make the check cheap** with `used` arrays, counters or bitmasks.
- **Find one answer:** return `bool` and stop at the first success. **All answers:** record and keep going. **Best answer:** keep a global best.
- **Order matters:** try the most limited cell or the largest item first, so that failures happen high in the tree.
- **Symmetry:** if two choices lead to the same situation with different names, try only one.
- **Grid paths:** mark the cell, explore its 4 neighbors, unmark it.
- **String cutting:** at index `start`, try every `end`, and continue only if the piece is legal.
- **N-Queens:** one queen per row. `row + col` names one diagonal direction and `row - col + n - 1` names the other.
- **Split into k equal groups:** check that the total divides by k, then use a bitmask memo of failed states (n up to about 16).
- **Branch and bound:** for a best-value problem, stop when even an optimistic estimate cannot beat the best answer so far.
- The worst case stays **exponential**. Small limits in the problem are your permission to use it.

## How to recognize it

Ask these four questions. If the first three answers are yes, and the fourth fits, think of constraint search.

1. Is the answer built from a **series of decisions**: which value in this cell, where to cut next, which group gets this item?
2. Do **rules** forbid some combinations, and can you often see that a rule is broken **before** all decisions are made?
3. Is the input **tiny**: a 6 x 6 grid, a 9 x 9 board, n up to about 20?
4. Do you need **all** solutions, **one** valid solution (or proof that none exists), or the **best** one when greedy fails and the state is too big for a DP table?

| Words or shape in the problem | What they tell you |
|---|---|
| "return all possible", "all distinct solutions" | You must list answers, so you must visit each one |
| "place n queens", "solve the puzzle", "fill the board" | One decision per row or cell, with rules between them |
| "the same cell may not be used more than once" | Grid path search with mark and unmark |
| "walk over every empty square exactly once" | Search over paths, counting the cells still unvisited |
| "partition s such that every substring is ..." | Cut the string, and test each piece before going deeper |
| "insert dots", "insert operators between digits" | One decision in each gap between characters |
| "divide into k subsets with equal sum", "use all sticks to make a square" | Assign items to buckets, with symmetry pruning or a bitmask memo |
| "minimize the maximum load", with n up to about 8 to 12 | Try assignments, and prune when the current maximum reaches the best |
| "remove the minimum number so that it is valid, return all results" | First count how many to remove, then search which ones |
| "can the graph be colored with m colors", m at least 3 | No fast general algorithm is known, so search |
| Limits such as `n <= 9`, `m * n <= 20`, `length <= 16` | Exponential search is expected: see [what constraints tell you](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md) |

### Which shape of search is it?

| Shape | One level of recursion decides | State to undo | Solved here |
|---|---|---|---|
| Walk on a grid | Which neighbor comes next | The visited mark | P1, P2, P12 |
| Cut a string | Where the next piece ends | The list of pieces | P3, P4 |
| Give each place a value | The color, column or digit of one place | The used sets | P5, P9, P10, P11 |
| Give each item a bucket | Which bucket gets this item | The bucket load | P6, P8 |
| Pick the next item of a group | Which unused item joins now | A used bitmask | P7 |
| Decide each gap or character | Which operator, or keep or remove | The expression text | P13, P14 |
| Take or skip, to maximize | Whether this item is in | Value and room left | P15 |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "all subsets", "all permutations", with no rules between items | [Subsets](02-backtracking-subsets.md), [permutations and combinations](03-backtracking-permutations-combinations.md) | There is nothing to prune except duplicates. |
| Only "how many ways", and different paths reach the same small state | [Dynamic programming](../09-dynamic-programming/01-dp-from-zero.md) | Solve each state once. |
| "fewest moves" to reach a goal | [BFS shortest path patterns](../08-graphs/04-bfs-shortest-path-patterns.md) | BFS meets states in order of distance. |
| "is there a path" in a grid, where cells may be reused | [Grid graphs](../08-graphs/03-grid-graphs.md) | Never unmark, so it is O(m * n). |
| Two colors only | [Bipartite check](../08-graphs/05-cycle-detection-and-bipartite.md) | The first color forces the rest of its connected part. |
| Knapsack with a small capacity | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | A table of size n * capacity is fast. |
| Subset sums with n about 30 to 40 | [Meet in the middle](08-meet-in-the-middle.md) | Searching two halves costs about 2^(n/2). |
| Min-max split into **contiguous** parts | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | With fixed order, a greedy scan can test a limit. |
| n is large, and a local choice is provably safe | [Greedy](06-greedy-foundations.md) | There is no need to try other choices. |

## 1. The idea in plain English

Think of a seating plan for a dinner. You fill the chairs one by one. When two people who must not sit together end up side by side, you do not finish the plan. You take the last person off the chair and try someone else.

Tiny problem: **seat A, B and C on 3 chairs in a row, so that A and B are not neighbors.**

```text
chair 1     chair 2     chair 3

   A -------- B          cut here: A next to B
   |
   +--------- C -------- B          solution ACB

   B -------- A          cut here
   |
   +--------- C -------- A          solution BCA

   C -------- A -------- B          rejected: A next to B
   |
   +--------- B -------- A          rejected
```

When you reject `AB` at chair 2, you skip every plan that starts with `AB`. That is **pruning**. With 12 people, one such rejection at chair 2 skips 10! = 3,628,800 complete plans.

## 2. The template: check, choose, explore, undo

Every search in this chapter has this skeleton. If all decisions are made, record the answer. Otherwise loop over the choices for the current decision. **Check** the choice and skip it if it breaks a rule. **Choose** it, **explore** by calling yourself, then **undo** it, so that the next choice starts from the same state.

The seating program below also counts the calls. Without the early check, the tree has 1 + 3 + 6 + 6 = 16 calls. With it, there are 10.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void seat(string& plan, vector<bool>& used, vector<string>& answers, int& calls) {
    calls++;
    const string people = "ABC";
    if (plan.size() == people.size()) {               // goal
        answers.push_back(plan);
        return;
    }
    for (int p = 0; p < (int)people.size(); p++) {    // choices for the next chair
        if (used[p]) continue;
        char next = people[p];
        if (!plan.empty()) {                          // check before going deeper
            char prev = plan.back();
            if ((prev == 'A' && next == 'B') || (prev == 'B' && next == 'A')) continue;
        }
        used[p] = true;                               // choose
        plan.push_back(next);
        seat(plan, used, answers, calls);             // explore
        plan.pop_back();                              // undo, in reverse order
        used[p] = false;
    }
}

int main() {
    string plan;
    vector<bool> used(3, false);
    vector<string> answers;
    int calls = 0;
    seat(plan, used, answers, calls);
    assert((answers == vector<string>{"ACB", "BCA"}));
    assert(calls == 10);
    assert(plan.empty() && !used[0] && !used[1] && !used[2]);  // every choice was undone
    cout << "All tests passed\n";
}
```

## 3. How to prune

| Tool | The question it asks | Example |
|---|---|---|
| Test before the search | Can any answer exist at all? | The total must divide by k (P6, P7) |
| Check each choice | Does this choice break a rule now? | Queen already on this diagonal (P9) |
| Look ahead by counting | Can the rest still be completed? | 3 IP parts cannot hold 10 digits (P4) |
| Most limited decision first | Which place has the fewest options? | Sudoku cell with one candidate (P11) |
| Hardest item first | Which item is most likely to fail? | Longest matchstick first (P6) |
| Break symmetry | Are two choices the same with different names? | Two empty buckets (P6, P8) |
| Remember failures | Have I already failed from this state? | Used-items bitmask (P7) |
| Bound the best case | Can this branch still beat my best? | Fractional knapsack bound (P15) |

A prune is correct only if you lose nothing: the cut branch has no valid answer, no better one, or (symmetry) only copies of answers you keep. Tell the interviewer which.

## 4. Branch and bound

**Branch and bound** is backtracking for "find the best" problems. You keep the best complete answer found so far. At each node you compute a **bound**: a value that no answer below this node can beat. If the bound is not better than your best, you cut the branch.

Tiny example: your best full route costs 10. A partial route already costs 12, and costs are never negative. You drop it.

Two things decide how well it works:

- **The bound must be optimistic.** It may promise too much, never too little. Otherwise you can cut the true best answer.
- **A tight bound and a good first answer** cut more. This is why you try the most promising choice first.

## 5. Knight's tour: a good move order

**What it is:** move a chess knight (2 squares in one direction, then 1 sideways) so that it visits every square of an n x n board exactly once. It does not need to return to the start.

Plain backtracking tries up to 8 moves at each of the n^2 - 1 steps, and it can wander for a very long time. **Warnsdorff's rule** orders the moves: go first to the square that has the **fewest onward moves**.

Tiny example on a 5 x 5 board. The knight started at `(0,0)` and moved to `(1,2)`. Square `(0,4)` now has only 1 free onward move. Each of the other four choices has 3. So try `(0,4)` first. If you leave a hard square for later, you may never get back to it.

**When it applies:** you need **one** valid solution, and you can score which choice is most in danger. It is a rule of thumb, not a proof. It does not change the worst case, so keep the backtracking underneath.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const int DR[8] = {-2, -2, -1, -1, 1, 1, 2, 2};
const int DC[8] = {-1, 1, -2, 2, -2, 2, -1, 1};

// In board, 0 means free and k means "visited as step k".
bool isFree(const vector<vector<int>>& board, int r, int c) {
    int n = board.size();
    return r >= 0 && r < n && c >= 0 && c < n && board[r][c] == 0;
}

bool walk(vector<vector<int>>& board, int r, int c, int step) {
    board[r][c] = step;
    if (step == (int)(board.size() * board.size())) return true;
    vector<pair<int, int>> options;  // (onward moves, direction)
    for (int d = 0; d < 8; d++) {
        int nr = r + DR[d], nc = c + DC[d], onward = 0;
        if (!isFree(board, nr, nc)) continue;
        for (int e = 0; e < 8; e++) onward += isFree(board, nr + DR[e], nc + DC[e]);
        options.push_back({onward, d});
    }
    sort(options.begin(), options.end());  // the most cut-off square first
    for (const auto& option : options) {
        int d = option.second;
        if (walk(board, r + DR[d], c + DC[d], step + 1)) return true;
    }
    board[r][c] = 0;
    return false;
}

// Returns the numbered board, or an empty vector if no tour starts at (r, c).
vector<vector<int>> knightTour(int n, int r, int c) {
    vector<vector<int>> board(n, vector<int>(n, 0));
    if (!walk(board, r, c, 1)) return {};
    return board;
}

bool isTour(const vector<vector<int>>& board) {
    int n = board.size();
    map<int, pair<int, int>> at;  // step number -> square
    for (int r = 0; r < n; r++)
        for (int c = 0; c < n; c++) at[board[r][c]] = {r, c};
    if ((int)at.size() != n * n || at.begin()->first != 1 || at.rbegin()->first != n * n) return false;
    for (int step = 2; step <= n * n; step++) {
        int dr = abs(at[step].first - at[step - 1].first);
        int dc = abs(at[step].second - at[step - 1].second);
        if (dr * dc != 2) return false;  // a knight moves 1 by 2
    }
    return true;
}

int main() {
    assert(isTour(knightTour(5, 0, 0)));
    assert(isTour(knightTour(8, 0, 0)));
    assert(knightTour(3, 0, 0).empty());  // the center cannot be reached
    assert(knightTour(4, 0, 0).empty());  // a 4 x 4 board has no tour
    cout << "All tests passed\n";
}
```

The worst case is O(8^(n^2)) time, since each step has at most 8 moves. Space is O(n^2) for the board and the call stack.

## 6. The largest number with at most k swaps

**What it is:** you may swap two digits at most k times. Make the largest number you can.

**Idea:** fill the positions from left to right. The best digit for position `pos` is the largest digit in the rest of the string. If it is already there, spend nothing. If not, spend one swap to bring it there. The largest digit may appear several times, so **try every copy**.

Tiny example with `"2199"` and k = 2:

```text
swap 2 with the last 9:    9192, then best second swap: 9912
swap 2 with the first 9:   9129, then best second swap: 9921   (larger)
```

Neither "always the first copy" nor "always the last copy" is right. For `"199"` with k = 1, the last copy wins (`991`, not `919`).

**When it applies:** small k and a short string, where each choice changes what later choices can do.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void fillFrom(string& digits, int pos, int swapsLeft, string& best) {
    best = max(best, digits);  // same length, so text order is number order
    int n = digits.size();
    if (swapsLeft == 0 || pos == n) return;
    char top = *max_element(digits.begin() + pos, digits.end());
    if (digits[pos] == top) {  // already right: do not waste a swap
        fillFrom(digits, pos + 1, swapsLeft, best);
        return;
    }
    for (int j = pos + 1; j < n; j++) {
        if (digits[j] != top) continue;
        swap(digits[pos], digits[j]);
        fillFrom(digits, pos + 1, swapsLeft - 1, best);
        swap(digits[pos], digits[j]);
    }
}

string largestWithSwaps(string digits, int k) {
    string best = digits;
    fillFrom(digits, 0, k, best);
    return best;
}

int main() {
    assert(largestWithSwaps("2199", 2) == "9921");
    assert(largestWithSwaps("199", 1) == "991");
    assert(largestWithSwaps("1234567", 4) == "7654321");  // 3 swaps are enough
    assert(largestWithSwaps("4321", 3) == "4321");        // already the largest
    cout << "All tests passed\n";
}
```

With n digits, there are at most n^k ways to choose the swap targets. Each way walks at most n positions at O(n) each, so time is O(n^(k+2)) in the worst case. Space is O(n).

## 7. Solved problems

### P1. Rat in a maze (Classic, Easy)

**Problem:** A rat starts at the top left of an n x n grid (n from 1 to 5) and wants the bottom right. Cells with 1 are open and cells with 0 are blocked. List every path that never repeats a cell, as a string of moves `D`, `L`, `R`, `U`, in alphabetical order.

**Example:** this maze gives `["DRDR", "RDDR"]`.

```text
1 1 0
1 1 0
0 1 1
```

**Pattern:** Backtracking: constraint search

**How to recognize it:** "List every path", "never repeats a cell", and a very small grid (n at most 5).

**Brute force:** Test every move string of length up to n^2 - 1, about 4^(n^2) of them.

**Key idea:** Extend the path one legal move at a time. Mark a cell while it is on the path. Unmark it when you leave, because **another path may use it**. Trying the moves in the order D, L, R, U produces the answers already sorted.

**Dry run:** on the example. A cell is written as `(row,col)`.

| Path so far | Rat is at | What happens |
|---|---|---|
| empty | (0,0) | try `D` |
| `D` | (1,0) | down is a wall, go `R` |
| `DR` | (1,1) | try `D` |
| `DRD` | (2,1) | `R` reaches the goal: record `DRDR` |
| `DR` | (1,1) | back, try `U` |
| `DRU` | (0,1) | no free neighbor: dead end |
| empty | (0,0) | back at the start, try `R` |
| `R` | (0,1) | go `D` |
| `RD` | (1,1) | try `D` |
| `RDD` | (2,1) | `R` reaches the goal: record `RDDR` |
| `RD` | (1,1) | back. `L` is a dead end |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void walk(vector<vector<int>>& maze, int r, int c, string& path, vector<string>& paths) {
    int n = maze.size();
    if (r < 0 || r >= n || c < 0 || c >= n || maze[r][c] == 0) return;
    if (r == n - 1 && c == n - 1) {
        paths.push_back(path);
        return;
    }
    maze[r][c] = 0;  // on the path: block it for the cells deeper down
    const int dr[4] = {1, 0, 0, -1};
    const int dc[4] = {0, -1, 1, 0};
    const char letter[4] = {'D', 'L', 'R', 'U'};
    for (int d = 0; d < 4; d++) {
        path.push_back(letter[d]);
        walk(maze, r + dr[d], c + dc[d], path, paths);
        path.pop_back();
    }
    maze[r][c] = 1;  // free it again for other paths
}

vector<string> findPaths(vector<vector<int>> maze) {
    vector<string> paths;
    string path;
    walk(maze, 0, 0, path, paths);
    return paths;
}

int main() {
    assert((findPaths({{1, 1, 0}, {1, 1, 0}, {0, 1, 1}}) == vector<string>{"DRDR", "RDDR"}));
    assert((findPaths({{1}}) == vector<string>{""}));        // already at the goal
    assert(findPaths({{0, 1}, {1, 1}}).empty());             // blocked start
    assert((findPaths({{1, 1}, {1, 1}}) == vector<string>{"DR", "RD"}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2 * 3^(n^2)) time in the worst case. After the first step a cell has at most 3 unvisited neighbors, and copying one path costs O(n^2). Space is O(n^2) for the call stack and path, plus the output.

### P2. Word Search ([LeetCode 79](https://leetcode.com/problems/word-search/), Medium)

**Problem:** Given a grid of letters and a word, decide if the word can be spelled by moving up, down, left or right, using each cell at most once.

**Example:** in the grid below, `"ABCCED"` gives `true`, and `"ABCB"` gives `false` because it would reuse the `B`.

```text
A B C E
S F C S
A D E E
```

**Pattern:** Backtracking: constraint search

**How to recognize it:** A path in a grid must match a given sequence, and a cell cannot be reused **on the same path**. The grid is at most 6 x 6.

**Brute force:** List every path of L cells, then compare each with the word: O(m * n * 3^L * L).

**Key idea:** `search(r, c, i)` asks: can `word[i..]` be spelled starting at this cell? Overwrite the cell with `#` while it is in use. Two cheap prunes help: reject if the grid has too few copies of some letter, and search the word backwards if its last letter is rarer than its first.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    bool search(vector<vector<char>>& board, const string& word, int r, int c, int i) {
        if (r < 0 || r >= (int)board.size() || c < 0 || c >= (int)board[0].size()) return false;
        if (board[r][c] != word[i]) return false;  // also rejects used cells ('#')
        if (i + 1 == (int)word.size()) return true;
        board[r][c] = '#';
        bool found = search(board, word, r + 1, c, i + 1) || search(board, word, r - 1, c, i + 1) ||
                     search(board, word, r, c + 1, i + 1) || search(board, word, r, c - 1, i + 1);
        board[r][c] = word[i];  // restore on success and on failure
        return found;
    }

public:
    bool exist(vector<vector<char>>& board, string word) {
        array<int, 128> have{}, need{};
        for (const auto& row : board)
            for (char ch : row) have[(int)ch]++;
        for (char ch : word)
            if (++need[(int)ch] > have[(int)ch]) return false;
        // Starting from the rarer end means fewer branches at the top of the tree.
        if (have[(int)word.front()] > have[(int)word.back()]) reverse(word.begin(), word.end());
        for (int r = 0; r < (int)board.size(); r++)
            for (int c = 0; c < (int)board[0].size(); c++)
                if (search(board, word, r, c, 0)) return true;
        return false;
    }
};

int main() {
    Solution solution;
    vector<vector<char>> board = {{'A', 'B', 'C', 'E'}, {'S', 'F', 'C', 'S'}, {'A', 'D', 'E', 'E'}};
    const auto original = board;
    assert(solution.exist(board, "ABCCED"));
    assert(!solution.exist(board, "ABCB"));
    assert(board == original);  // every mark was removed
    vector<vector<char>> one = {{'a'}};
    assert(solution.exist(one, "a"));
    assert(!solution.exist(one, "aa"));
    // A failed branch marks cells that the real path needs later.
    vector<vector<char>> tricky = {{'A', 'B', 'C', 'E'}, {'S', 'F', 'E', 'S'}, {'A', 'D', 'E', 'E'}};
    assert(solution.exist(tricky, "ABCESEEEFS"));
    cout << "All tests passed\n";
}
```

**Complexity:** For an m x n grid and a word of length L, time is O(m * n * 3^L): each start branches into at most 4 first moves and then at most 3. Space is O(L) for the call stack. The count tables have a fixed size.

**Follow-up:** "Search many words at once." Put them in a [trie](../07-trees/13-trie.md) and follow it from each start cell, so shared prefixes are searched once.

### P3. Palindrome Partitioning ([LeetCode 131](https://leetcode.com/problems/palindrome-partitioning/), Medium)

**Problem:** Cut the string `s` into pieces so that every piece is a palindrome (it reads the same both ways). Return every way to do it.

**Example:** `"aab"` gives `[["a","a","b"], ["aa","b"]]`.

**Pattern:** Backtracking: constraint search

**How to recognize it:** "Partition the string so that **every** piece is ...", "return all", and length at most 16.

**Brute force:** Build all 2^(n-1) ways to cut, then test every piece.

**Key idea:** At index `start`, try each end of the next piece. Go deeper only if that piece is a palindrome. Precompute `isPal[i][j]`: the ends must match, and the inside must be a palindrome or have at most one letter.

**Dry run:** on `"aab"`.

| start | Piece | Palindrome? | Pieces after | Result |
|---|---|---|---|---|
| 0 | `a` | yes | [a] | go to 1 |
| 1 | `a` | yes | [a, a] | go to 2 |
| 2 | `b` | yes | [a, a, b] | end reached: record |
| 1 | `ab` | no | [a] | skip |
| 0 | `aa` | yes | [aa] | go to 2 |
| 2 | `b` | yes | [aa, b] | end reached: record |
| 0 | `aab` | no | [] | skip |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    void cut(const string& s, int start, const vector<vector<bool>>& isPal,
             vector<string>& pieces, vector<vector<string>>& result) {
        if (start == (int)s.size()) {
            result.push_back(pieces);
            return;
        }
        for (int end = start; end < (int)s.size(); end++) {
            if (!isPal[start][end]) continue;  // a longer piece may still work
            pieces.push_back(s.substr(start, end - start + 1));
            cut(s, end + 1, isPal, pieces, result);
            pieces.pop_back();
        }
    }

public:
    vector<vector<string>> partition(string s) {
        int n = s.size();
        vector<vector<bool>> isPal(n, vector<bool>(n, false));
        for (int i = n - 1; i >= 0; i--)  // the inside (i+1, j-1) must be ready first
            for (int j = i; j < n; j++)
                isPal[i][j] = s[i] == s[j] && (j - i < 2 || isPal[i + 1][j - 1]);
        vector<vector<string>> result;
        vector<string> pieces;
        cut(s, 0, isPal, pieces, result);
        return result;
    }
};

int main() {
    Solution solution;
    using Cuts = vector<vector<string>>;
    assert((solution.partition("aab") == Cuts{{"a", "a", "b"}, {"aa", "b"}}));
    assert((solution.partition("a") == Cuts{{"a"}}));
    assert((solution.partition("aaa") == Cuts{{"a", "a", "a"}, {"a", "aa"}, {"aa", "a"}, {"aaa"}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time, since there are at most 2^(n-1) partitions and each costs O(n) to build and copy. The table costs O(n^2). Space is O(n^2), plus the output.

**Follow-up:** "Only the minimum number of cuts." See [palindrome DP](../09-dynamic-programming/08-palindrome-dp.md).

### P4. Restore IP Addresses ([LeetCode 93](https://leetcode.com/problems/restore-ip-addresses/), Medium)

**Problem:** Insert three dots into a string of digits so that it becomes a valid IP address: four numbers from 0 to 255, none with a leading zero. Use all digits in order. Return all results.

**Example:** `"25525511135"` gives `["255.255.11.135", "255.255.111.35"]`.

**Pattern:** Backtracking: constraint search

**How to recognize it:** String cutting again, with a fixed number of pieces and a rule for each piece.

**Brute force:** Try every place for the three dots, about n^3 / 6 triples, and validate each result.

**Key idea:** Each part has 1, 2 or 3 digits. Prune by counting: if `partsLeft` parts remain, the digits left must be at least `partsLeft` and at most `3 * partsLeft`. A part that starts with `0` can only be `0` itself.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    void cut(const string& s, int start, int partsLeft, const string& address, vector<string>& result) {
        int left = (int)s.size() - start;
        if (left < partsLeft || left > 3 * partsLeft) return;  // cannot finish
        if (partsLeft == 0) {                                  // so left is 0 too
            result.push_back(address);
            return;
        }
        int value = 0;
        for (int len = 1; len <= 3 && len <= left; len++) {
            value = value * 10 + (s[start + len - 1] - '0');
            if (value > 255) break;  // longer parts are even larger
            string dot = address.empty() ? "" : ".";
            cut(s, start + len, partsLeft - 1, address + dot + s.substr(start, len), result);
            if (value == 0) break;   // "0" is fine, "0x" has a leading zero
        }
    }

public:
    vector<string> restoreIpAddresses(string s) {
        vector<string> result;
        cut(s, 0, 4, "", result);
        return result;
    }
};

int main() {
    Solution solution;
    using List = vector<string>;
    assert((solution.restoreIpAddresses("25525511135") == List{"255.255.11.135", "255.255.111.35"}));
    assert((solution.restoreIpAddresses("0000") == List{"0.0.0.0"}));
    assert((solution.restoreIpAddresses("101023") ==
            List{"1.0.10.23", "1.0.102.3", "10.1.0.23", "10.10.2.3", "101.0.2.3"}));
    assert(solution.restoreIpAddresses("111").empty());  // too short
    assert(solution.restoreIpAddresses("256256256256").empty());  // every 3-digit part is too big
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space. There are at most 3^4 = 81 ways to choose four part lengths, and input longer than 12 digits is rejected in the first call.

### P5. Graph m-coloring (Classic, Medium)

**Problem:** Give each of the n vertices (n at least 1) one of m colors, so that no edge joins two vertices of the same color. The graph has no self loops. Return one coloring, or nothing if there is none.

**Example:** a square `0-1-2-3-0` with the diagonal `0-2` works with 3 colors, for example `[0, 1, 2, 1]`. With 2 colors it is impossible, because `0, 1, 2` form a triangle.

**Pattern:** Backtracking: constraint search, Graph coloring

**How to recognize it:** Items need labels, some pairs must differ, and only m labels exist. Exam slots, radio frequencies and register assignment are this problem in disguise.

**Brute force:** Try all m^n colorings and check all E edges: O(m^n * (n + E)).

**Key idea:** Color one vertex at a time, and compare only with its neighbors. The colors are interchangeable names, so **offer at most one color that is not used yet**.

**Dry run:** the example with m = 2. Vertex 0 takes color 0 and vertex 1 takes color 1. Vertex 2 clashes with both, so you go back. Vertex 1 has no other color. Vertex 0 was offered only color 0. The answer is "no".

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool paint(int v, int used, int m, const vector<vector<int>>& adj, vector<int>& color) {
    if (v == (int)adj.size()) return true;
    int limit = min(m, used + 1);  // colors 0..used-1 appear already, plus one new color
    for (int c = 0; c < limit; c++) {
        bool clash = false;
        for (int u : adj[v]) clash = clash || color[u] == c;
        if (clash) continue;
        color[v] = c;
        if (paint(v + 1, max(used, c + 1), m, adj, color)) return true;
        color[v] = -1;
    }
    return false;
}

vector<int> colorGraph(int n, const vector<pair<int, int>>& edges, int m) {
    vector<vector<int>> adj(n);
    for (auto [a, b] : edges) {
        adj[a].push_back(b);
        adj[b].push_back(a);
    }
    vector<int> color(n, -1);
    if (!paint(0, 0, m, adj, color)) return {};
    return color;
}

int main() {
    vector<pair<int, int>> square = {{0, 1}, {1, 2}, {2, 3}, {3, 0}, {0, 2}};
    assert((colorGraph(4, square, 3) == vector<int>{0, 1, 2, 1}));
    assert(colorGraph(4, square, 2).empty());
    assert((colorGraph(1, {}, 1) == vector<int>{0}));
    vector<pair<int, int>> ring = {{0, 1}, {1, 2}, {2, 3}, {3, 4}, {4, 0}};
    assert(colorGraph(5, ring, 2).empty());  // odd cycle
    assert(!colorGraph(5, ring, 3).empty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m^n) time in the worst case for m at least 2. Space is O(n + E) for the graph, colors and stack.

**Follow-up:** "Faster?" Color the vertex with the fewest legal colors next. For m = 2 use a [bipartite check](../08-graphs/05-cycle-detection-and-bipartite.md). For m at least 3 the problem is [NP-complete](09-np-hard-and-approximation.md): no fast algorithm is known.

### P6. Matchsticks to Square ([LeetCode 473](https://leetcode.com/problems/matchsticks-to-square/), Medium)

**Problem:** Use every stick exactly once, without breaking any, to form a square. Return whether it is possible.

**Example:** `[10,10,4,4,3,3,3,3]` gives `true`: sides `10`, `10`, `4+3+3` and `4+3+3`.

**Pattern:** Backtracking: constraint search

**How to recognize it:** "Use all items" and "equal sides" means 4 buckets with the same target. At most 15 sticks.

**Brute force:** Give each stick one of 4 sides: 4^15 is about a billion assignments.

**Key idea:** The target is `total / 4`. Place **long sticks first**, because they fail early. Never overfill a side. Sides with equal length are interchangeable, so **try only the first of them**.

**Dry run:** on the example, target 10. `s` lists the four side lengths.

| Stick | s before | Action |
|---|---|---|
| 10, 10 | [0,0,0,0] | fill two sides |
| 4, 4 | [10,10,0,0] | both go on side 3: [10,10,8,0] |
| 3, 3, 3 | [10,10,8,0] | only side 4 has room: it reaches 9 |
| 3 | [10,10,8,9] | no room anywhere: back up to the second 4 |
| 4 | [10,10,4,0] | move it to side 4: [10,10,4,4] |
| 3, 3, 3, 3 | [10,10,4,4] | sides 3 and 4 both reach 10: true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    bool place(const vector<int>& sticks, int i, array<long long, 4>& sides, long long target) {
        if (i == (int)sticks.size()) return true;  // no side overfilled, so all four are full
        for (int s = 0; s < 4; s++) {
            if (sides[s] + sticks[i] > target) continue;
            // An earlier side of this length was tried. Swapping their names changes nothing.
            if (find(sides.begin(), sides.begin() + s, sides[s]) != sides.begin() + s) continue;
            sides[s] += sticks[i];
            bool done = place(sticks, i + 1, sides, target);
            sides[s] -= sticks[i];
            if (done) return true;
        }
        return false;
    }

public:
    bool makesquare(vector<int>& matchsticks) {
        long long total = accumulate(matchsticks.begin(), matchsticks.end(), 0LL);
        if (total % 4 != 0) return false;
        sort(matchsticks.rbegin(), matchsticks.rend());
        if (matchsticks[0] > total / 4) return false;
        array<long long, 4> sides{};
        return place(matchsticks, 0, sides, total / 4);
    }
};

int main() {
    Solution solution;
    auto check = [&](vector<int> sticks) { return solution.makesquare(sticks); };
    assert(check({10, 10, 4, 4, 3, 3, 3, 3}));
    assert(check({1, 1, 2, 2, 2}));
    assert(!check({3, 3, 3, 3, 4}));  // total 16, but nothing fits beside a 3
    assert(!check(vector<int>(15, 100000000)));  // total divides by 4, equal sticks do not
    cout << "All tests passed\n";
}
```

**Complexity:** O(4^n) time in the worst case, after O(n log n) sorting. Space is O(n) for the call stack.

### P7. Partition to K Equal Sum Subsets ([LeetCode 698](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/), Medium)

**Problem:** Can the positive numbers in `nums` be divided into k non-empty groups with equal sums?

**Example:** `nums = [1,2,2,3], k = 2` gives `true`: `{1,3}` and `{2,2}`.

**Pattern:** Backtracking: constraint search, Bitmask DP

**How to recognize it:** "k groups with equal sums" is P6 with k sides. `n <= 16` points to a **bitmask**: an integer whose bit i says whether item i is used ([bit manipulation](../05-core-patterns/17-bit-manipulation.md)).

**Brute force:** Give each number one of k groups: O(k^n).

**Key idea:** Fill **one group at a time**. A group never goes over `target`, so the sum of the used items tells you everything: how many groups are closed, and `sum % target` in the open one. So the bitmask alone is the state. If a mask failed once, it always fails: store that in a **memo** (a table of results you already know).

**Dry run:** on the example, target 4. The two 2s are written `2a` and `2b`.

| Used | Open group holds | Next | Result |
|---|---|---|---|
| none | 0 | 1 | go on |
| 1 | 1 | 2a | go on |
| 1, 2a | 3 | 2b is too big, so stop | mark failed |
| 1 | 1 | 2b | go on |
| 1, 2b | 3 | 2a is too big, so stop | mark failed |
| 1 | 1 | 3 | group closes |
| 1, 3 | 0 | 2a, then 2b | all used: true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    bool extend(const vector<int>& nums, int used, int open, int target, vector<char>& failed) {
        int n = nums.size();
        if (used == (1 << n) - 1) return true;
        if (failed[used]) return false;
        for (int i = 0; i < n; i++) {
            if (used & (1 << i)) continue;
            if (open + nums[i] > target) break;  // sorted: the later ones are too big as well
            if (extend(nums, used | (1 << i), (open + nums[i]) % target, target, failed)) return true;
        }
        failed[used] = 1;
        return false;
    }

public:
    bool canPartitionKSubsets(vector<int>& nums, int k) {
        int total = accumulate(nums.begin(), nums.end(), 0);  // at most 16 * 10^4
        if (total % k != 0) return false;
        sort(nums.begin(), nums.end());
        if (nums.back() > total / k) return false;
        vector<char> failed(1 << nums.size(), 0);
        return extend(nums, 0, 0, total / k, failed);
    }
};

int main() {
    Solution solution;
    auto check = [&](vector<int> nums, int k) { return solution.canPartitionKSubsets(nums, k); };
    assert(check({1, 2, 2, 3}, 2));
    assert(check({4, 3, 2, 3, 5, 2, 1}, 4));
    assert(!check({1, 2, 3, 4}, 3));           // total 10 does not divide by 3
    assert(!check({2, 2, 2, 2, 3, 4, 5}, 4));  // total 20 divides, but the 4 needs a 1
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time, because each mask is expanded at most once with n choices. Space is O(2^n) for the memo plus O(n) stack.

### P8. Fair Distribution of Cookies ([LeetCode 2305](https://leetcode.com/problems/fair-distribution-of-cookies/), Medium)

**Problem:** Give every bag of cookies, unopened, to one of k children. The unfairness is the largest total any child gets. Return the smallest possible unfairness.

**Example:** `cookies = [3,2,2], k = 2` gives `4`: one child gets `3`, the other `2+2`.

**Pattern:** Backtracking: constraint search, Branch and bound

**How to recognize it:** "Minimize the maximum", items go to any of k groups (not contiguous), and at most 8 bags.

**Brute force:** All k^n assignments, up to 8^8, about 17 million.

**Key idea:** The current maximum can only grow. So if it already **reaches the best answer**, cut the branch. Also, all children with nothing are the same, so give a bag to only one of them.

**Dry run:** on the example, bags in order 3, 2, 2.

| Loads after the move | best | Note |
|---|---|---|
| [3,0] | none | the other empty child is the same |
| [5,0] | none | |
| [7,0] | 7 | all bags given |
| [5,2] | 5 | all bags given |
| [3,2] | 5 | |
| [5,2] | 5 | not made: 5 is not better than 5 |
| [3,4] | 4 | all bags given |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    void give(const vector<int>& bags, int i, vector<int>& load, int worst, int& best) {
        if (i == (int)bags.size()) {
            best = worst;  // we only get here when worst < best
            return;
        }
        for (int child = 0; child < (int)load.size(); child++) {
            int next = max(worst, load[child] + bags[i]);
            if (next < best) {
                load[child] += bags[i];
                give(bags, i + 1, load, next, best);
                load[child] -= bags[i];
            }
            if (load[child] == 0) break;  // later empty children give the same results
        }
    }

public:
    int distributeCookies(vector<int>& cookies, int k) {
        sort(cookies.rbegin(), cookies.rend());  // big bags raise the maximum early
        vector<int> load(k, 0);
        int best = INT_MAX;
        give(cookies, 0, load, 0, best);
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> bags, int k) { return solution.distributeCookies(bags, k); };
    assert(run({3, 2, 2}, 2) == 4);
    assert(run({8, 15, 10, 20, 8}, 2) == 31);
    assert(run({6, 1, 3, 2, 2, 4, 1, 2}, 3) == 7);
    assert(run(vector<int>(8, 100000), 8) == 100000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(k^n) time in the worst case, after sorting. Space is O(n + k).

### P9. N-Queens ([LeetCode 51](https://leetcode.com/problems/n-queens/), Hard)

**Problem:** Place n queens on an n x n board so that no two share a row, column or diagonal. Return every solution as a list of strings with `Q` and `.`.

**Example:** `n = 4` has 2 solutions. One is `[".Q..", "...Q", "Q...", "..Q."]`.

**Pattern:** Backtracking: constraint search

**How to recognize it:** Place items so that no two attack each other, return all layouts, n at most 9.

**Brute force:** Test every set of n squares. For n = 8 that is over 4 billion sets.

**Key idea:** Exactly one queen goes in each row, so recurse row by row. Squares on one diagonal share `row + col`. Squares on the other share `row - col`. Add n - 1 so the index is not negative. Three boolean arrays answer "is this square attacked?" in O(1).

```text
row + col            row - col + 3     (n = 4)
0 1 2 3              3 2 1 0
1 2 3 4              4 3 2 1
2 3 4 5              5 4 3 2
3 4 5 6              6 5 4 3
```

**Dry run:** n = 4. `[0,3]` means: row 0 has its queen in column 0, row 1 in column 3.

| Queens | Next row | Safe columns | Action |
|---|---|---|---|
| [] | 0 | 0 1 2 3 | try 0 |
| [0] | 1 | 2 3 | try 2 |
| [0,2] | 2 | none | back, try 3 |
| [0,3] | 2 | 1 | try 1 |
| [0,3,1] | 3 | none | back to row 0, try 1 |
| [1] | 1 | 3 | try 3 |
| [1,3] | 2 | 0 | try 0 |
| [1,3,0] | 3 | 2 | try 2 |
| [1,3,0,2] | 4 | all rows done | record |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    void placeRow(int row, vector<string>& board, vector<bool>& col, vector<bool>& sum,
                  vector<bool>& diff, vector<vector<string>>& result) {
        int n = board.size();
        if (row == n) {
            result.push_back(board);
            return;
        }
        for (int c = 0; c < n; c++) {
            int s = row + c, d = row - c + n - 1;
            if (col[c] || sum[s] || diff[d]) continue;
            col[c] = sum[s] = diff[d] = true;
            board[row][c] = 'Q';
            placeRow(row + 1, board, col, sum, diff, result);
            board[row][c] = '.';
            col[c] = sum[s] = diff[d] = false;
        }
    }

public:
    vector<vector<string>> solveNQueens(int n) {
        vector<string> board(n, string(n, '.'));
        vector<bool> col(n), sum(2 * n - 1), diff(2 * n - 1);
        vector<vector<string>> result;
        placeRow(0, board, col, sum, diff, result);
        return result;
    }
};

int main() {
    Solution solution;
    vector<vector<string>> four = {{".Q..", "...Q", "Q...", "..Q."}, {"..Q.", "Q...", "...Q", ".Q.."}};
    assert(solution.solveNQueens(4) == four);
    assert((solution.solveNQueens(1) == vector<vector<string>>{{"Q"}}));
    assert(solution.solveNQueens(2).empty());
    assert(solution.solveNQueens(8).size() == 92);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * n!) time for the search, since row r has at most n - r free columns and each call loops over n columns. Copying S solutions adds O(S * n^2). Space is O(n^2) for the board and arrays, plus the output.

### P10. N-Queens II ([LeetCode 52](https://leetcode.com/problems/n-queens-ii/), Hard)

**Problem:** Return only the **number** of n-queens solutions, for n from 1 to 9.

**Example:** `n = 4` gives `2`.

**Pattern:** Backtracking: constraint search, Bit manipulation

**How to recognize it:** The same rules as P9, but only a count. No board is needed, so the state fits in three integers.

**Key idea:** Bit i means column i. Keep the used columns, and the columns attacked **in the current row** by each diagonal direction. Going down one row, one diagonal attack moves one column up (`<< 1`) and the other moves one down (`>> 1`). `open & -open` picks the lowest safe column.

For n = 4, after a queen in column 0 of row 0 (bit 0 is written on the right):

```text
cols   = 0001
higher = 0010    the diagonal moving to higher columns
lower  = 0000    the diagonal moving to lower columns
open   = 1100    columns 2 and 3, as in the P9 table
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int countRows(int full, int cols, int higher, int lower) {
        if (cols == full) return 1;  // n columns used means n queens placed
        int open = full & ~(cols | higher | lower);
        int total = 0;
        while (open != 0) {
            int bit = open & -open;
            open -= bit;
            total += countRows(full, cols | bit, (higher | bit) << 1, (lower | bit) >> 1);
        }
        return total;
    }

public:
    int totalNQueens(int n) {
        return countRows((1 << n) - 1, 0, 0, 0);
    }
};

int main() {
    Solution solution;
    assert(solution.totalNQueens(4) == 2);
    assert(solution.totalNQueens(1) == 1);
    assert(solution.totalNQueens(2) == 0);
    assert(solution.totalNQueens(6) == 4);
    assert(solution.totalNQueens(9) == 352);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n!) time, because row r has at most n - r safe columns and the loop visits only those. Space is O(n) for the call stack.

### P11. Sudoku Solver ([LeetCode 37](https://leetcode.com/problems/sudoku-solver/), Hard)

**Problem:** Fill the `.` cells of a 9 x 9 board so that each row, column and 3 x 3 box has the digits 1 to 9 once. The input has exactly one solution. Change the board in place.

**Example:** for a puzzle that starts as below, the top row becomes `534678912`.

```text
5 3 . | . 7 . | . . .
6 . . | 1 9 5 | . . .
. 9 8 | . . . | . 6 .
```

**Pattern:** Backtracking: constraint search

**How to recognize it:** A fixed board, "fill the empty cells", and three kinds of "no repeats" rules.

**Key idea:** Keep one 9-bit mask of used digits for each row, column and box. Box number is `r / 3 * 3 + c / 3`. Always fill **the empty cell with the fewest candidates**. A cell with one candidate needs no guess. A cell with none proves a dead end at once. Bit tools: `__builtin_popcount(x)` counts 1 bits, `x & -x` keeps the lowest one, `__builtin_ctz(x)` gives its position, `x &= x - 1` removes it.

**Dry run:** choosing a cell in the sample puzzle.

| Cell | In its row | In its column | In its box | Candidates |
|---|---|---|---|---|
| (0,2) | 3 5 7 | 8 | 3 5 6 8 9 | 1 2 4 |
| (4,4) | 1 3 4 8 | 1 2 6 7 8 9 | 2 3 6 8 | 5 |

So (4,4) is a much better cell to fill first than (0,2): there is nothing to guess.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    struct Used { array<int, 9> row{}, col{}, box{}; };

    static void toggle(Used& used, int r, int c, int bit) {  // add or remove a digit
        used.row[r] ^= bit;
        used.col[c] ^= bit;
        used.box[r / 3 * 3 + c / 3] ^= bit;
    }
    bool fillBoard(vector<vector<char>>& board, Used& used) {
        int bestRow = -1, bestCol = -1, bestMask = 0, fewest = 10;
        for (int r = 0; r < 9; r++)
            for (int c = 0; c < 9; c++) {
                if (board[r][c] != '.') continue;
                int mask = 511 & ~(used.row[r] | used.col[c] | used.box[r / 3 * 3 + c / 3]);
                if (__builtin_popcount(mask) < fewest) {
                    fewest = __builtin_popcount(mask);
                    bestRow = r, bestCol = c, bestMask = mask;
                }
            }
        if (bestRow == -1) return true;  // no empty cell: solved
        for (int mask = bestMask; mask != 0; mask &= mask - 1) {
            int bit = mask & -mask;
            board[bestRow][bestCol] = '1' + __builtin_ctz(bit);
            toggle(used, bestRow, bestCol, bit);
            if (fillBoard(board, used)) return true;  // keep the digits on the board
            toggle(used, bestRow, bestCol, bit);
        }
        board[bestRow][bestCol] = '.';
        return false;
    }

public:
    void solveSudoku(vector<vector<char>>& board) {
        Used used;
        for (int r = 0; r < 9; r++)
            for (int c = 0; c < 9; c++)
                if (board[r][c] != '.') toggle(used, r, c, 1 << (board[r][c] - '1'));
        fillBoard(board, used);
    }
};

vector<vector<char>> toBoard(const vector<string>& rows) {
    vector<vector<char>> board;
    for (const string& row : rows) board.emplace_back(row.begin(), row.end());
    return board;
}

int main() {
    Solution solution;
    auto board = toBoard({"53..7....", "6..195...", ".98....6.", "8...6...3", "4..8.3..1",
                          "7...2...6", ".6....28.", "...419..5", "....8..79"});
    solution.solveSudoku(board);
    assert(board == toBoard({"534678912", "672195348", "198342567", "859761423", "426853791",
                             "713924856", "961537284", "287419635", "345286179"}));
    auto hard = toBoard({"8........", "..36.....", ".7..9.2..", ".5...7...", "....457..",
                         "...1...3.", "..1....68", "..85...1.", ".9....4.."});
    solution.solveSudoku(hard);  // needs wrong guesses and undos
    assert(hard == toBoard({"812753649", "943682175", "675491283", "154237896", "369845721",
                            "287169534", "521974368", "438526917", "796318452"}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(9^e) time in the worst case for e empty cells, times O(81) to choose a cell. The board size is fixed, so in theory this is a constant. Space is O(e) for the stack.

### P12. Unique Paths III ([LeetCode 980](https://leetcode.com/problems/unique-paths-iii/), Hard)

**Problem:** In a grid, 1 is the start, 2 is the end (one of each), 0 is empty and -1 is a wall. Count the 4-direction paths from start to end that visit **every** non-wall cell exactly once.

**Example:** `[[1,0,0],[0,0,2]]` gives `1`: down, right, up, right, down.

**Pattern:** Backtracking: constraint search

**How to recognize it:** "Every square exactly once" is a path that depends on all visited cells, and `m * n <= 20`.

**Brute force:** Try every order of the empty cells and check that neighbors in the order touch: O(k! * k) for k cells.

**Key idea:** Walk from the start, marking cells as walls while you are on them. Count how many cells still need a visit. Reaching the end counts only if that number is 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // toVisit: start and empty cells that the path has not used yet.
    int walk(vector<vector<int>>& grid, int r, int c, int toVisit) {
        if (r < 0 || r >= (int)grid.size() || c < 0 || c >= (int)grid[0].size()) return 0;
        if (grid[r][c] == -1) return 0;
        if (grid[r][c] == 2) return toVisit == 0 ? 1 : 0;
        int original = grid[r][c];
        grid[r][c] = -1;
        int total = walk(grid, r + 1, c, toVisit - 1) + walk(grid, r - 1, c, toVisit - 1) +
                    walk(grid, r, c + 1, toVisit - 1) + walk(grid, r, c - 1, toVisit - 1);
        grid[r][c] = original;
        return total;
    }

public:
    int uniquePathsIII(vector<vector<int>>& grid) {
        int toVisit = 0, startRow = 0, startCol = 0;
        for (int r = 0; r < (int)grid.size(); r++)
            for (int c = 0; c < (int)grid[0].size(); c++) {
                if (grid[r][c] == 0 || grid[r][c] == 1) toVisit++;
                if (grid[r][c] == 1) startRow = r, startCol = c;
            }
        return walk(grid, startRow, startCol, toVisit);
    }
};

int main() {
    Solution solution;
    auto count = [&](vector<vector<int>> grid) { return solution.uniquePathsIII(grid); };
    assert(count({{1, 0, 0}, {0, 0, 2}}) == 1);
    assert(count({{1, 0, 0, 0}, {0, 0, 0, 0}, {0, 0, 0, 2}}) == 4);
    assert(count({{0, 1}, {2, 0}}) == 0);
    assert(count({{1, 2}}) == 1);     // no empty cells at all
    assert(count({{1, 2, 0}}) == 0);  // the end blocks the way to the last cell
    cout << "All tests passed\n";
}
```

**Complexity:** O(3^(mn)) time in the worst case, since after the first step there are at most 3 ways on. Space is O(mn) for the call stack.

**Follow-up:** "Speed it up." Memoize on (cell, visited mask): O(mn * 2^(mn)) states. It counts [Hamiltonian paths](../08-graphs/14-euler-and-hamiltonian-paths.md).

### P13. Expression Add Operators ([LeetCode 282](https://leetcode.com/problems/expression-add-operators/), Hard)

**Problem:** Put `+`, `-`, `*` or nothing into each gap of a digit string so that the expression equals `target`. Numbers may not have a leading zero. Return all such expressions.

**Example:** `num = "232", target = 8` gives `["2*3+2", "2+3*2"]`.

**Pattern:** Backtracking: constraint search

**How to recognize it:** "Insert operators between digits", "return all expressions", length at most 10.

**Brute force:** Build all 4^(n-1) strings, then parse each one. Instead, evaluate **while** building.

**Key idea:** `*` binds tighter than `+` and `-`. So remember `last`, the signed term added most recently. To multiply by `cur`, take `last` out and put `last * cur` back: `value - last + last * cur`.

**Dry run:** some branches on `"232"`.

| Expression | value | last | How |
|---|---|---|---|
| `2` | 2 | 2 | first number |
| `2+3` | 5 | 3 | |
| `2+3*2` | 8 | 6 | 5 - 3 + 3*2: record |
| `2-3` | -1 | -3 | |
| `2-3*2` | -4 | -6 | -1 - (-3) + (-3)*2 |
| `2*3` | 6 | 6 | 2 - 2 + 2*3 |
| `2*3+2` | 8 | 2 | record |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    void build(const string& num, int pos, long long value, long long last, long long target,
               string& expr, vector<string>& result) {
        if (pos == (int)num.size()) {
            if (value == target) result.push_back(expr);
            return;
        }
        size_t length = expr.size();
        long long cur = 0;  // 10 digits do not fit in int
        for (int end = pos; end < (int)num.size(); end++) {
            if (end > pos && num[pos] == '0') break;  // no leading zero
            cur = cur * 10 + (num[end] - '0');
            string text = num.substr(pos, end - pos + 1);
            auto go = [&](const string& op, long long newValue, long long newLast) {
                expr += op + text;
                build(num, end + 1, newValue, newLast, target, expr, result);
                expr.resize(length);  // undo
            };
            if (pos == 0) {
                go("", cur, cur);  // no operator before the first number
            } else {
                go("+", value + cur, cur);
                go("-", value - cur, -cur);
                go("*", value - last + last * cur, last * cur);
            }
        }
    }

public:
    vector<string> addOperators(string num, int target) {
        vector<string> result;
        string expr;
        build(num, 0, 0, 0, target, expr, result);
        return result;
    }
};

int main() {
    Solution solution;
    auto run = [&](const string& num, int target) {
        vector<string> found = solution.addOperators(num, target);
        sort(found.begin(), found.end());
        return found;
    };
    using List = vector<string>;
    assert((run("232", 8) == List{"2*3+2", "2+3*2"}));
    assert((run("123", 6) == List{"1*2*3", "1+2+3"}));
    assert((run("105", 5) == List{"1*0+5", "10-5"}));  // "1*05" is not allowed
    assert((run("00", 0) == List{"0*0", "0+0", "0-0"}));
    List big = run("2147483647", 2147483647);  // large numbers must not overflow
    assert(binary_search(big.begin(), big.end(), "2147483647"));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 4^n) time, since there are 4^(n-1) expressions and each step copies O(n) characters. Space is O(n) for the stack and `expr`, plus the output: the `text` pieces held along one path do not overlap, so together they have at most n characters.

### P14. Remove Invalid Parentheses ([LeetCode 301](https://leetcode.com/problems/remove-invalid-parentheses/), Hard)

**Problem:** A string has letters and parentheses. Remove as **few** parentheses as possible so that they match. Return all different results.

**Example:** `"()())()"` gives `["(())()", "()()()"]`.

**Pattern:** Backtracking: constraint search

**How to recognize it:** "Minimum removals" **and** "return all results", with at most 20 parentheses.

**Brute force:** Try all 2^p subsets of the p parentheses, validate each, and keep the longest valid ones.

**Key idea:** First count what must go, in one scan. Keep the number of unmatched `(`. A `)` with nothing to match must be removed. At the end, the unmatched `(` must be removed too. No valid result can remove fewer of either kind, so every minimum result removes exactly these counts. Then search which ones. Never keep a `)` when no `(` is open.

**Dry run:** `"()())()"` (indexes 0 to 6) needs one `)` removed. Removing index 1 gives `(())()`. Removing index 3 or index 4 gives the same text `()()()`, and the set keeps one copy. Removing index 6 is never reached, because keeping index 4 is illegal: nothing is open there.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    void build(const string& s, int i, int dropOpen, int dropClose, int open, string& kept,
               unordered_set<string>& found) {
        if (i == (int)s.size()) {
            // Both budgets used up means that the kept string is balanced.
            if (dropOpen == 0 && dropClose == 0) found.insert(kept);
            return;
        }
        char ch = s[i];
        if (ch == '(' && dropOpen > 0) build(s, i + 1, dropOpen - 1, dropClose, open, kept, found);
        if (ch == ')' && dropClose > 0) build(s, i + 1, dropOpen, dropClose - 1, open, kept, found);
        if (ch == ')' && open == 0) return;  // keeping it can never be repaired
        int change = ch == '(' ? 1 : ch == ')' ? -1 : 0;
        kept.push_back(ch);
        build(s, i + 1, dropOpen, dropClose, open + change, kept, found);
        kept.pop_back();
    }

public:
    vector<string> removeInvalidParentheses(string s) {
        int dropOpen = 0, dropClose = 0;
        for (char ch : s) {
            if (ch == '(') dropOpen++;
            if (ch == ')') {
                if (dropOpen > 0) dropOpen--;
                else dropClose++;
            }
        }
        unordered_set<string> found;
        string kept;
        build(s, 0, dropOpen, dropClose, 0, kept, found);
        return vector<string>(found.begin(), found.end());
    }
};

int main() {
    Solution solution;
    auto run = [&](const string& s) {
        vector<string> found = solution.removeInvalidParentheses(s);
        sort(found.begin(), found.end());
        return found;
    };
    using List = vector<string>;
    assert((run("()())()") == List{"(())()", "()()()"}));
    assert((run("(a)())()") == List{"(a())()", "(a)()()"}));
    assert((run(")(") == List{""}));
    assert((run("abc") == List{"abc"}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time in the worst case, since each character is kept or removed. Storing a result in the hash set costs O(n) on average. Space is O(n) for the stack, plus the results.

**Follow-up:** "Only one valid result is needed." No search: delete the unmatched ones with a [stack](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) in O(n).

### P15. Branch and bound for 0/1 knapsack (Classic, Hard)

**Problem:** Each item has a weight (at least 1) and a value (at least 0), both integers up to 10^9. Take each item at most once, within a total weight of `capacity` (0 to 10^9). Return the largest total value. There are at most 40 items.

**Example:** capacity 6, items (weight, value) `(4,20), (3,12), (3,12)` give `24`. Taking the best ratio first gets only 20.

**Pattern:** Branch and bound

**How to recognize it:** A knapsack whose capacity is far too large for a table, with a small number of items.

**Brute force:** Try all 2^n subsets: O(n * 2^n).

**Key idea:** Sort by value per weight, highest first. For the **bound**, pretend you may cut items: fill the room in that order, and take a fraction of the first item that does not fit. No whole-item choice can beat this. If the bound is not above `best`, cut.

**Dry run:** on the example. A, B and C are the three items in order.

| Decided so far | Room | Value | Bound | best | Action |
|---|---|---|---|---|---|
| nothing | 6 | 0 | 20 + 8 = 28 | 0 | take A |
| A | 2 | 20 | 28 | 20 | B and C are too heavy, nothing improves |
| skip A | 6 | 0 | 24 | 20 | take B |
| skip A, take B | 3 | 12 | 24 | 20 | take C |
| take B and C | 0 | 24 | | 24 | new best |
| skip A and B | 6 | 0 | 12 | 24 | cut |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Item { long long weight, value; };

long long optimisticBound(const vector<Item>& items, int i, long long room, long long value) {
    for (; i < (int)items.size(); i++) {
        if (items[i].weight > room)  // rounding down is safe: real totals are integers
            return value + items[i].value * room / items[i].weight;
        room -= items[i].weight;
        value += items[i].value;
    }
    return value;
}

void branch(const vector<Item>& items, int i, long long room, long long value, long long& best) {
    best = max(best, value);  // what we hold now is already a legal choice
    if (i == (int)items.size() || optimisticBound(items, i, room, value) <= best) return;
    if (items[i].weight <= room)
        branch(items, i + 1, room - items[i].weight, value + items[i].value, best);
    branch(items, i + 1, room, value, best);
}

long long knapsack(vector<Item> items, long long capacity) {
    sort(items.begin(), items.end(), [](const Item& a, const Item& b) {
        return a.value * b.weight > b.value * a.weight;  // higher ratio first, no division
    });
    long long best = 0;
    branch(items, 0, capacity, 0, best);
    return best;
}

int main() {
    assert(knapsack({{4, 20}, {3, 12}, {3, 12}}, 6) == 24);
    assert(knapsack({}, 10) == 0);
    assert(knapsack({{5, 7}}, 4) == 0);  // nothing fits
    assert(knapsack({{1000000000, 1000000000}, {1, 2}}, 1000000000) == 1000000000);
    assert(knapsack({{1, 1}, {10, 9}}, 10) == 9);  // the best ratio is not in the answer
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time in the worst case, because the bound costs O(n) at each node. Good bounds cut most nodes on many inputs, but nothing guarantees it. Space is O(n).

**Follow-up:** "When would you use DP instead?" When the capacity is small: [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) runs in O(n * capacity). For about 40 items with a guaranteed limit, use [meet in the middle](08-meet-in-the-middle.md).

## Common pitfalls

1. **Not undoing on every path.** An early `return true` can leave marks behind. Restore first, then return, unless the board itself is the answer (P11).
2. **Not stopping after success.** If a find-one search returns `void`, it keeps going and undoes the solution. Return `bool` and pass it up.
3. **Checking rules only at the end.** The result is right, but you explore every dead branch. Test each choice as you make it.
4. **False symmetry.** "Try only one empty bucket" is right only when buckets are identical. If they have different sizes or names that matter, you lose answers.
5. **A memo with an incomplete state.** In P7, `failed[open]` (only the open group's sum) is wrong, because different used items can give the same sum.
6. **A bound that is too low.** A greedy whole-item value is not an upper bound for knapsack (P15: it gives 20, the answer is 24). A bound must never be below the true best of the branch.
7. **Pruning "sum is too big" with negative numbers.** A later negative number can bring the sum back. This prune needs values that are never negative.

## Practice list

- [ ] [Path with Maximum Gold](https://leetcode.com/problems/path-with-maximum-gold/) (LeetCode 1219, Medium): mark and unmark, keep the best sum.
- [ ] [Beautiful Arrangement](https://leetcode.com/problems/beautiful-arrangement/) (LeetCode 526, Medium): fill positions, check at once.
- [ ] [Split Array into Fibonacci Sequence](https://leetcode.com/problems/split-array-into-fibonacci-sequence/) (LeetCode 842, Medium): prune when a piece passes the needed sum.
- [ ] [Word Break II](https://leetcode.com/problems/word-break-ii/) (LeetCode 140, Hard): cut the string, memoize the answers for each suffix.
- [ ] [Word Search II](https://leetcode.com/problems/word-search-ii/) (LeetCode 212, Hard): walk the grid and a trie together.
- [ ] [Find Minimum Time to Finish All Jobs](https://leetcode.com/problems/find-minimum-time-to-finish-all-jobs/) (LeetCode 1723, Hard): P8 with more jobs, so prune well.

## Interview questions

<details>
<summary><strong>Q1. What is the difference between brute force and backtracking?</strong></summary>

Brute force builds every complete candidate and then tests it. Backtracking tests a candidate while building it, so one broken rule skips all its completions. The worst case is usually still exponential.

</details>

<details>
<summary><strong>Q2. In the k-partition problem, why is the bitmask enough as the state?</strong></summary>

I fill one group at a time and never overfill it. So the sum of the used numbers fixes how full the open group is. Two paths with the same mask have the same remaining task, which gives at most 2^n states.

</details>

<details>
<summary><strong>Q3. How do you choose between backtracking and dynamic programming?</strong></summary>

I ask what the future depends on. If it is a small state that many paths reach, such as an index and a remaining sum, I use DP. If I must list all solutions, or the state is the whole board or path, I use backtracking.

</details>

<details>
<summary><strong>Q4. What makes a bound in branch and bound correct and useful?</strong></summary>

Correct means optimistic: for a maximum, it is never below the best value inside the branch. Useful means close to that value and cheap to compute. For knapsack, I use fractional knapsack on the remaining items.

</details>
