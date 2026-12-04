# Grid DP

> **Level:** Beginner · **Priority:** T1 · **Time:** 300 min · **Read first:** [Dynamic programming from zero](01-dp-from-zero.md), [1D dynamic programming](02-one-dimensional-dp.md) · **Next:** [0/1 knapsack](04-zero-one-knapsack.md)

Grid DP solves problems on a table of cells, where the answer for one cell is built from the answers of a few neighbour cells. Interviewers use it to check that you can define a state and a correct fill order.

## Quick revision

- **DP (dynamic programming)** means: solve small subproblems once, save their answers, and build bigger answers from them.
- The basic **state** (what one table entry means) is `dp[r][c]`: the answer for the path or shape that **ends** at row `r`, column `c`.
- Moves only right and down: `dp[r][c]` uses the cell above and the cell to the left.
- **Count paths:** add the two. **Cheapest path:** take the `min` of the two, then add the cell.
- A blocked cell has 0 paths. In a `min` problem, a missing neighbour is "infinity", never 0.
- **One row is enough** when row `r` needs only row `r - 1` and itself. Before the update, `row[c]` is the cell above. `row[c - 1]` is already the cell to the left.
- If you also need the **diagonal** cell, save it in a variable before you overwrite it.
- **Triangle:** go from the bottom row up. The answer ends in one cell.
- **Squares of 1s:** `dp = 1 + min(up, left, diagonal)` for a `1` cell. The largest `dp` is the largest side. The sum of all `dp` is the number of squares.
- **Backward DP:** when the right choice depends on what comes later (minimum starting health), define the state about the future and fill from the end.
- **Two walkers:** move both at the same time, and put both positions in one state. Count a shared cell once.
- **Pair score:** `best[p] - |p - c|` splits into `(best[p] + p) - c` for `p <= c`, and `(best[p] - p) + c` for `p >= c`. Keep a running maximum of the part with `p`.
- You cannot usually fill a table this way if moves go in all four directions. Think of [BFS](../08-graphs/04-bfs-shortest-path-patterns.md) or [Dijkstra](../08-graphs/08-dijkstra.md).
- To return the path itself, keep the full table and walk backwards.

## How to recognize it

Ask these four questions. If all four answers are yes, use grid DP.

1. Is the input a table: a grid, a triangle, or rows where you choose one item per row?
2. Is there an order of cells in which each cell needs only **earlier** cells? Moves such as "only right or down" or "only to the next row" give this order.
3. Does the problem ask for a **count of ways**, a **best value**, or a **shape** that ends at each cell?
4. Is the cell (plus a little extra information) all that matters for the future? How you reached the cell must not change what you may do next.

| Words in the problem | What they tell you |
|---|---|
| "can only move down or right" | `dp[r][c]` from the top and the left |
| "how many unique paths", "number of ways to reach" | Add the answers of the previous cells |
| "minimum path sum", "maximum points on a path" | Take `min` or `max` of the previous cells, then add the cell |
| "obstacle", "blocked cell" | That cell gets 0 ways, or infinite cost |
| "adjacent index in the row below", "falling path" | Row by row. Each cell is reached from at most 2 or 3 cells of the row above |
| "largest square of 1s", "count square submatrices" | `dp[r][c]` describes squares whose bottom-right corner is `(r, c)` |
| "minimum initial health", "value must never drop below 1" | Backward DP, from the end to the start |
| "go to the end and come back", "two robots collect" | Two walkers in one state |
| "pick one cell in each row", "lose `abs(c1 - c2)`" | Row by row, with a running best from the left and from the right |
| "four directions, but each step must go to a larger value" | Still DP: the moves cannot form a loop. Use [DFS](../08-graphs/02-bfs-and-dfs.md) (depth-first search) and save each cell's answer |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Four directions, fewest steps | [BFS shortest path](../08-graphs/04-bfs-shortest-path-patterns.md) | A path may go back up, so there is no fixed fill order. BFS (breadth-first search) visits cells by distance. |
| Four directions with different non-negative costs | [Dijkstra](../08-graphs/08-dijkstra.md) | Same loop problem, and steps do not cost the same. |
| "number of islands", "connected region" | [Grid graphs](../08-graphs/03-grid-graphs.md) | The question is about connection, not about a path with a direction. |
| Four directions, no cell twice, find the best route on a tiny grid | [Backtracking](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | The future depends on every cell already used, so question 4 fails. |
| "largest **rectangle** of 1s" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | A rectangle has two free sides. The three-neighbour rule for squares does not work. |
| "sum of a given rectangle", many queries | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | Nothing is chosen. You only add up fixed areas. |
| A few columns (about 15 or less), with rules between the whole of two rows | [Bitmask DP](12-bitmask-dp.md) | The state must remember which cells of a row are used. |
| A table whose rows and columns are letters of two strings | [LCS and edit distance](07-lcs-and-edit-distance.md) (LCS: longest common subsequence) | The table looks the same, but the moves mean "use a letter". |

## 1. The idea in plain English

Think of a city where all streets are one-way: you may walk only east or south. You stand at the north-west corner. You want to know how many different routes lead to each corner.

You do not need to list the routes. To reach a corner, your last step came from the north or from the west. So:

**routes to a corner = routes to the corner above + routes to the corner on the left.**

Here is a 3 by 3 grid. The corners on the top row and on the left column have only one route, a straight line.

```text
1 -> 1 -> 1
|    |    |
v    v    v
1 -> 2 -> 3
|    |    |
v    v    v
1 -> 3 -> 6      6 routes reach the bottom-right corner
```

Each number is computed once, from two numbers you already have. That is grid DP.

## 2. How to design a grid DP

Answer five questions, in this order. [Dynamic programming from zero](01-dp-from-zero.md) explains them in general.

| Question | For counting routes |
|---|---|
| 1. What does the state mean, in words? | `dp[r][c]` is the number of routes from the start to `(r, c)` |
| 2. Which earlier states does it use (the **transition**)? | `dp[r-1][c] + dp[r][c-1]` |
| 3. What are the base cases? | `dp[0][0] = 1`. A cell outside the grid has 0 routes |
| 4. In which order do you fill? | Row by row, left to right |
| 5. Where is the answer? | `dp[m-1][n-1]` |

Most grid problems change only the transition:

| Goal | Transition for cell `(r, c)` | Value outside the grid |
|---|---|---|
| Count paths | `up + left` | 0 |
| Cheapest path | `cost + min(up, left)` | infinity |
| Cheapest falling path | `cost + min(upLeft, up, upRight)` | infinity |
| Side of the largest square of 1s ending here | `1 + min(up, left, diagonal)` if the cell is 1, else 0 | 0 |

The value outside the grid must be harmless. It must never add a path, and it must never win a `min`.

## 3. From a table to one row

A full table needs O(m * n) space for `m` rows and `n` columns. But row `r` reads only row `r - 1` and row `r`. So you can keep **one row** and overwrite it from left to right.

Watch the row while it counts routes in a grid with 4 columns. At the moment you update `row[c]`:

- `row[c]` still holds the value from the previous row. That is **up**.
- `row[c - 1]` was just updated. That is **left**.

```text
start (row 0)      [1, 1, 1, 1]
row 1, c = 1       [1, 2, 1, 1]     2 = up 1 + left 1
row 1, c = 2       [1, 2, 3, 1]     3 = up 1 + left 2
row 1, c = 3       [1, 2, 3, 4]     4 = up 1 + left 3
row 2, finished    [1, 3, 6, 10]
```

So the whole transition becomes one line:

```cpp snippet
for (int r = 1; r < m; r++)
    for (int c = 1; c < n; c++)
        row[c] += row[c - 1];  // old row[c] is "up", row[c - 1] is "left"
```

**The diagonal needs one more variable.** The cell up and to the left is the old `row[c - 1]`, and you have already overwritten it. Save each old value just before you replace it:

```cpp snippet
int diagonal = 0;
for (int c = 1; c <= n; c++) {
    int up = row[c];                // old value, before the update
    // ... compute the new row[c] from up, row[c - 1] and diagonal
    diagonal = up;                  // it is the diagonal of the next column
}
```

You pay one price for one row: the earlier rows are gone, so you cannot walk back to rebuild the path.

## 4. Forward or backward

A **forward** state describes the past: "the best way from the start to this cell". A **backward** state describes the future: "what I need from this cell to the end".

For path counts and path sums, both directions work. Sometimes only one direction works with a single number. Suppose your health must stay at 1 or more, and two routes reach the same room:

| Route | Rooms on the way | Health change so far | Starting health it needed |
|---|---|---|---|
| A | -5, +10 | +5 | 6 |
| B | -1, 0 | -1 | 2 |

Which one should you keep? If the next room is `0`, B is better: it needs 2 instead of 6. If the next room is `-20`, A is better. With A you must start with 16, and with B you must start with 22. Neither route wins in all cases, so a forward state must remember both numbers.

A backward state needs one number: "how much health must I have on entering this room?". [P9](#p9-dungeon-game-leetcode-174-hard) solves it.

## 5. Split a pair score into two parts

Some scores use two positions at once. Take `values = [8, 1, 5, 2, 6]`. Choose `i < j` to maximize `values[i] + values[j] - (j - i)`.

Trying all pairs costs O(n^2). Instead, rewrite the score so that each part uses only one index:

```text
values[i] + values[j] - (j - i)  =  (values[i] + i)  +  (values[j] - j)
                                     only i             only j
```

Now walk `j` from left to right. For each `j` you need only the largest `values[i] + i` seen before it. Call it the **running best**.

| j | values[j] - j | Running best of values[i] + i, i < j | Score for this j | Best |
|---|---|---|---|---|
| 1 | 0 | 8 | 8 | 8 |
| 2 | 3 | 8 | 11 | 11 |
| 3 | -1 | 8 | 7 | 11 |
| 4 | 2 | 8 | 10 | 11 |

The answer is 11, from `i = 0`, `j = 2`. The same move is taught on arrays in [Left and right scans](../05-core-patterns/22-left-and-right-scans.md). In grid DP it speeds up the step from one row to the next, as in [P8](#p8-maximum-number-of-points-with-cost-leetcode-1937-medium).

## 6. Two walkers at once

Some problems send two walkers through one grid, and a cell's reward can be taken only once. Planning one walker first and the other second can fail, because the first one does not care what it leaves behind.

So move them **together**. One state holds both positions, and one transition tries every pair of moves. This works cheaply when both walkers advance at the same speed: then they share a row, or a step count, and the state loses one dimension.

```text
step count k = r + c for moves right and down

0 1 2 3
1 2 3 4        after k steps, a walker is on a cell marked k
2 3 4 5
3 4 5 6
```

Because both walkers are always on the same `k`, they can meet on a cell only at the same moment. That makes "count it once" a simple test. See [P10](#p10-cherry-pickup-ii-leetcode-1463-hard) and [P11](#p11-cherry-pickup-leetcode-741-hard).

## 7. Solved problems

### P1. Unique Paths ([LeetCode 62](https://leetcode.com/problems/unique-paths/), Medium)

**Problem:** A robot starts at the top-left cell of an `m x n` grid and moves only right or down. Count the paths to the bottom-right cell. Here `1 <= m, n <= 100`, and the answer is at most 2 * 10^9.

**Example:** `m = 3, n = 4` gives `10`. Every path has 2 moves down and 3 moves right, in some order.

**Pattern:** Grid DP

**How to recognize it:** "Only right or down" gives a fill order. "How many paths" means you add the answers of the two previous cells.

**Brute force:** Recurse from the start and try both moves. This walks every path one by one. There are C(m+n-2, m-1) paths, where C(a, b) is the number of ways to choose b of a things. That grows exponentially when both sides grow. The recursion goes m + n deep.

**Key idea:** The last step into a cell came from above or from the left. These two groups of paths are different, and together they are all the paths. So add them.

**Dry run:** the full table for `m = 3, n = 4`.

| | c=0 | c=1 | c=2 | c=3 |
|---|---|---|---|---|
| r=0 | 1 | 1 | 1 | 1 |
| r=1 | 1 | 2 | 3 | 4 |
| r=2 | 1 | 3 | 6 | **10** |

The code keeps only one of these rows at a time.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int uniquePaths(int m, int n) {
        vector<int> row(n, 1);  // top row: one straight path to each cell
        for (int r = 1; r < m; r++)
            for (int c = 1; c < n; c++)
                row[c] += row[c - 1];  // old row[c] is "up", row[c - 1] is "left"
        return row[n - 1];
    }

    // The same answer from the formula C(m + n - 2, m - 1).
    int uniquePathsByFormula(int m, int n) {
        int moves = m + n - 2, down = m - 1;
        long long result = 1;
        for (int i = 1; i <= down; i++)
            result = result * (moves - down + i) / i;  // exact: now result = C(moves - down + i, i)
        return (int)result;
    }
};

int main() {
    Solution solution;
    assert(solution.uniquePaths(3, 4) == 10);
    assert(solution.uniquePaths(1, 1) == 1);       // already at the goal
    assert(solution.uniquePaths(1, 100) == 1);     // one straight line
    assert(solution.uniquePathsByFormula(3, 7) == 28);
    assert(solution.uniquePathsByFormula(17, 18) == 1166803110);  // C(33, 16), close to the limit
    assert(solution.uniquePaths(17, 18) == 1166803110);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, one addition per cell. O(n) space for the row. `int` is safe, because no cell is larger than the final answer. The formula takes O(m) time and O(1) space.

**Edge cases:** one row or one column gives 1.

**Follow-up:** "Can you avoid the table?" Yes. You only choose which of the m + n - 2 moves go down, so the answer is C(m+n-2, m-1) (see [Combinatorics](../11-math-geometry-games/04-combinatorics.md)). The formula stops working as soon as there are obstacles.

### P2. Unique Paths II ([LeetCode 63](https://leetcode.com/problems/unique-paths-ii/), Medium)

**Problem:** The same robot, but some cells hold an obstacle (`1`). Count the paths that avoid them. The grid is at most 100 by 100, and the answer is at most 2 * 10^9.

**Example:** `[[0,0,0],[0,1,0],[0,0,0]]` gives `2`: one path goes around the top, one around the bottom.

**Pattern:** Grid DP

**How to recognize it:** It is P1 plus "obstacle". An obstacle only changes the value of its own cell.

**Brute force:** Walk every path and drop the blocked ones. Exponential time.

**Key idea:** No path can stand on an obstacle, so its count is 0. Every other cell adds up and left as before. The table for the example:

```text
1 1 1
1 0 1
1 1 2
```

Do not fill the whole first row with 1. After an obstacle in the first row, the cells to its right cannot be reached.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int uniquePathsWithObstacles(vector<vector<int>>& obstacleGrid) {
        int n = obstacleGrid[0].size();
        vector<unsigned int> row(n, 0);  // unsigned: see Complexity
        row[0] = 1;                      // one way to be at the start
        for (const vector<int>& line : obstacleGrid) {
            for (int c = 0; c < n; c++) {
                if (line[c] == 1) row[c] = 0;       // nothing can stand here
                else if (c > 0) row[c] += row[c - 1];
            }
        }
        return (int)row[n - 1];
    }
};

int main() {
    Solution solution;
    vector<vector<int>> grid = {{0, 0, 0}, {0, 1, 0}, {0, 0, 0}};
    assert(solution.uniquePathsWithObstacles(grid) == 2);
    vector<vector<int>> blockedStart = {{1, 0}, {0, 0}};
    assert(solution.uniquePathsWithObstacles(blockedStart) == 0);
    vector<vector<int>> firstRow = {{0, 1, 0}};  // the cell after the obstacle is cut off
    assert(solution.uniquePathsWithObstacles(firstRow) == 0);
    // A 40 x 40 grid with a walled-in goal: some middle counts do not fit in 32 bits.
    vector<vector<int>> walled(40, vector<int>(40, 0));
    walled[38][39] = walled[39][38] = 1;
    assert(solution.uniquePathsWithObstacles(walled) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time and O(n) space. About the type: a cell that **cannot** reach the goal may hold a count far above the final answer. With `int` that is overflow, which C++ does not define. Unsigned numbers wrap around instead, which is allowed. Each value is then the true count modulo 2^32. The final answer is smaller than 2^32, so it is exact.

**Edge cases:** the start or the goal is blocked (answer 0); a whole row or column of obstacles.

**Follow-up:** "You may remove one obstacle." Add a third dimension: the number of removals used so far, 0 or 1.

### P3. Minimum Path Sum ([LeetCode 64](https://leetcode.com/problems/minimum-path-sum/), Medium)

**Problem:** Each cell holds a number from 0 to 200. Find the smallest sum of a path from the top-left to the bottom-right cell, moving only right or down. The grid is at most 200 by 200.

**Example:** `[[1,3,1],[1,5,1],[4,2,1]]` gives `7`, from the path `1, 3, 1, 1, 1`.

**Pattern:** Grid DP

**How to recognize it:** "Minimum sum" over paths that move right or down.

**Brute force:** Add up every path. Exponential time. **Greedy** (always step to the smaller neighbour) is fast but wrong. Here it takes `1, 1, 4, 2, 1`, which is 9.

**Key idea:** The cheapest way into a cell is its own number plus the cheaper of the two cheapest ways into the previous cells.

**Dry run:** `dp[r][c] = grid[r][c] + min(up, left)`.

| Row of grid | Row of dp | Note |
|---|---|---|
| `1 3 1` | `1 4 5` | only "left" exists |
| `1 5 1` | `2 7 6` | 7 = 5 + min(4, 2), 6 = 1 + min(5, 7) |
| `4 2 1` | `6 8 7` | 8 = 2 + min(7, 6), 7 = 1 + min(6, 8) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minPathSum(vector<vector<int>>& grid) {
        int n = grid[0].size();
        vector<int> row(n, INT_MAX);  // above the first row there is no path
        row[0] = 0;                   // except into the start cell
        for (const vector<int>& line : grid) {
            row[0] += line[0];
            for (int c = 1; c < n; c++)
                row[c] = line[c] + min(row[c], row[c - 1]);
        }
        return row[n - 1];
    }
};

// Follow-up: return the numbers on one cheapest path. This needs the full table.
vector<int> cheapestPath(const vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    vector<vector<int>> dp = grid;
    for (int r = 0; r < m; r++)
        for (int c = 0; c < n; c++) {
            if (r == 0 && c == 0) continue;
            int up = r > 0 ? dp[r - 1][c] : INT_MAX;
            int left = c > 0 ? dp[r][c - 1] : INT_MAX;
            dp[r][c] += min(up, left);
        }
    vector<int> path;
    int r = m - 1, c = n - 1;
    while (r > 0 || c > 0) {
        path.push_back(grid[r][c]);
        // go back to the neighbour that gave the minimum
        if (c == 0 || (r > 0 && dp[r - 1][c] <= dp[r][c - 1])) r--;
        else c--;
    }
    path.push_back(grid[0][0]);
    reverse(path.begin(), path.end());
    return path;
}

int main() {
    Solution solution;
    vector<vector<int>> grid = {{1, 3, 1}, {1, 5, 1}, {4, 2, 1}};
    assert(solution.minPathSum(grid) == 7);
    assert((cheapestPath(grid) == vector<int>{1, 3, 1, 1, 1}));
    vector<vector<int>> one = {{5}};  // start and goal are the same cell
    assert(solution.minPathSum(one) == 5);
    assert((cheapestPath(one) == vector<int>{5}));
    vector<vector<int>> column = {{1}, {2}, {3}};  // only one path exists
    assert(solution.minPathSum(column) == 6);
    cout << "All tests passed\n";
}
```

**Complexity:** `minPathSum` takes O(m * n) time and O(n) space. `cheapestPath` takes O(m * n) time and space, because walking back needs every row. The largest sum is 399 cells * 200, so `int` is enough.

**Edge cases:** one cell; one row or one column.

**Follow-up:** "Can you use O(1) extra space?" Write the `dp` values into `grid` itself. Ask first whether you may change the input.

### P4. Triangle ([LeetCode 120](https://leetcode.com/problems/triangle/), Medium)

**Problem:** Row `i` of a triangle has `i + 1` numbers. Walk from the top to the bottom. From index `i` you may step to index `i` or `i + 1` in the next row. Find the smallest sum. There are at most 200 rows, and values are from -10^4 to 10^4.

**Example:** `[[2],[3,4],[6,5,7],[4,1,8,3]]` gives `11`, from `2, 3, 5, 1`.

```text
      2
     3 4
    6 5 7
   4 1 8 3
```

**Pattern:** Grid DP

**How to recognize it:** Row by row, each cell has two possible next cells. A triangle is half of a grid.

**Brute force:** Try all `2^(n-1)` paths for `n` rows.

**Key idea:** Fill from the **bottom**. Let `best[i]` be the cheapest sum from this cell down to the last row. It is the cell plus the smaller of the two cells below. Going up, every cell has both children, so there are no border cases, and the answer ends in one place.

**Dry run:**

| Row | best after this row |
|---|---|
| `4 1 8 3` | `[4, 1, 8, 3]` |
| `6 5 7` | `[7, 6, 10]` |
| `3 4` | `[9, 10]` |
| `2` | `[11]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumTotal(vector<vector<int>>& triangle) {
        vector<int> best = triangle.back();  // from the last row, the sum is the cell itself
        for (int r = (int)triangle.size() - 2; r >= 0; r--)
            for (int i = 0; i <= r; i++)  // left to right: best[i + 1] is still the old value
                best[i] = triangle[r][i] + min(best[i], best[i + 1]);
        return best[0];
    }
};

int main() {
    Solution solution;
    vector<vector<int>> triangle = {{2}, {3, 4}, {6, 5, 7}, {4, 1, 8, 3}};
    assert(solution.minimumTotal(triangle) == 11);
    vector<vector<int>> single = {{-10}};
    assert(solution.minimumTotal(single) == -10);
    vector<vector<int>> trap = {{1}, {2, 3}, {100, 100, 1}};  // greedy goes left and pays 103
    assert(solution.minimumTotal(trap) == 5);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time for `n` rows, because there are n(n+1)/2 cells. O(n) extra space for one row.

**Edge cases:** one row; negative numbers.

**Follow-up:** "Solve it from the top." It works, but the two ends of each row have only one parent, and you must take the minimum of the last row at the end.

### P5. Minimum Falling Path Sum ([LeetCode 931](https://leetcode.com/problems/minimum-falling-path-sum/), Medium)

**Problem:** In an `n x n` matrix, a falling path takes one cell from each row. The next cell is directly below, or below and one column to the left or right. Find the smallest sum. Here `n <= 100` and values are from -100 to 100.

**Example:** `[[2,1,3],[6,5,4],[7,8,9]]` gives `13`, for example from `1, 5, 7`.

**Pattern:** Grid DP

**How to recognize it:** One cell per row, and the column may change by at most 1. You may start in any column and end in any column.

**Brute force:** From each of `n` starts there are up to `3^(n-1)` paths.

**Key idea:** The best sum ending at `(r, c)` is the cell plus the smallest of up to three sums in the row above. Use two rows: in a single row, the old `row[c - 1]` is overwritten before you read it.

**Dry run:**

| Row of matrix | Best sums ending in each column |
|---|---|
| `2 1 3` | `2 1 3` |
| `6 5 4` | `7 6 5` |
| `7 8 9` | `13 13 14` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minFallingPathSum(vector<vector<int>>& matrix) {
        int n = matrix.size();
        vector<int> previous = matrix[0], current(n);  // a path may start in any column
        for (int r = 1; r < n; r++) {
            for (int c = 0; c < n; c++) {
                int best = previous[c];
                if (c > 0) best = min(best, previous[c - 1]);
                if (c + 1 < n) best = min(best, previous[c + 1]);
                current[c] = matrix[r][c] + best;
            }
            swap(previous, current);
        }
        return *min_element(previous.begin(), previous.end());  // and end in any column
    }
};

int main() {
    Solution solution;
    vector<vector<int>> matrix = {{2, 1, 3}, {6, 5, 4}, {7, 8, 9}};
    assert(solution.minFallingPathSum(matrix) == 13);
    vector<vector<int>> one = {{-7}};
    assert(solution.minFallingPathSum(one) == -7);
    vector<vector<int>> negative = {{-19, 57}, {-40, -5}};  // -19 then -40
    assert(solution.minFallingPathSum(negative) == -59);
    vector<vector<int>> far = {{1, 50, 50}, {50, 50, 1}, {50, 50, 50}};  // the two 1s are too far apart
    assert(solution.minFallingPathSum(far) == 101);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, constant work per cell. O(n) space for two rows.

**Edge cases:** `n = 1`; all values negative, so do not start a minimum at 0.

**Follow-up:** "Neighbouring rows must use **different** columns, with any distance." This is [Minimum Falling Path Sum II](https://leetcode.com/problems/minimum-falling-path-sum-ii/). Keep only the smallest and second smallest sums of the previous row. That gives O(n^2) instead of O(n^3).

### P6. Maximal Square ([LeetCode 221](https://leetcode.com/problems/maximal-square/), Medium)

**Problem:** In a grid of the characters `'0'` and `'1'`, find the largest square that holds only `'1'`, and return its **area**. The grid is at most 300 by 300.

**Example:** the grid below gives `9`. Its largest square has side 3.

```text
1 1 1 0
1 1 1 1
1 1 1 1
```

**Pattern:** Grid DP

**How to recognize it:** "Largest square of ones". A big square is made of overlapping smaller squares, so neighbours can share their work.

**Brute force:** Try every top-left corner and every side length, then check all cells inside. With a square grid of side n, that is O(n^5), or O(n^4) if you grow each square one border at a time.

**Key idea:** Let `dp[r][c]` be the side of the largest square of ones whose **bottom-right corner** is `(r, c)`. For a `'1'` cell:

`dp[r][c] = 1 + min(up, left, diagonal)`

Why is this exact? A square of side `k` at this corner contains a square of side `k - 1` ending at the cell above, at the cell to the left, and at the diagonal cell. So all three are at least `k - 1`. In the other direction, if all three are at least `k - 1`, those three squares plus the cell itself cover the whole `k x k` square.

```text
D D U      D = covered by the diagonal square (it may also be covered by others)
D D U      U = added by the square above
L L X      L = added by the square on the left,  X = the cell itself       (k = 3)
```

**Dry run:** the `dp` table for the example.

| | c=0 | c=1 | c=2 | c=3 |
|---|---|---|---|---|
| r=0 | 1 | 1 | 1 | 0 |
| r=1 | 1 | 2 | 2 | 1 |
| r=2 | 1 | 2 | **3** | 2 |

At `(2, 3)`: up is 1, left is 3, diagonal is 2. The smallest is 1, so the value is 2. The weakest neighbour limits the square.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximalSquare(vector<vector<char>>& matrix) {
        int n = matrix[0].size();
        vector<int> row(n + 1, 0);  // row[0] is a column of zeros outside the grid
        int side = 0;
        for (const vector<char>& line : matrix) {
            int diagonal = 0;
            for (int c = 1; c <= n; c++) {
                int up = row[c];
                if (line[c - 1] == '1') row[c] = 1 + min({up, row[c - 1], diagonal});
                else row[c] = 0;  // must be reset: the row still holds the old value
                side = max(side, row[c]);
                diagonal = up;
            }
        }
        return side * side;
    }
};

int main() {
    Solution solution;
    vector<vector<char>> grid = {{'1', '1', '1', '0'}, {'1', '1', '1', '1'}, {'1', '1', '1', '1'}};
    assert(solution.maximalSquare(grid) == 9);
    vector<vector<char>> zero = {{'0'}};
    assert(solution.maximalSquare(zero) == 0);
    vector<vector<char>> cross = {{'0', '1'}, {'1', '0'}};  // two ones, but only side 1
    assert(solution.maximalSquare(cross) == 1);
    vector<vector<char>> hole = {{'1', '1'}, {'1', '0'}, {'1', '1'}};  // fails without the reset
    assert(solution.maximalSquare(hole) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, constant work per cell. O(n) space for the row.

**Edge cases:** no ones (answer 0); a single row (answer 0 or 1).

**Follow-up:** "Largest rectangle instead of square." The three-neighbour rule fails. Treat each row as the base of a histogram and use a monotonic stack: [Maximal Rectangle](../05-core-patterns/12-monotonic-stack.md) is solved there.

### P7. Count Square Submatrices with All Ones ([LeetCode 1277](https://leetcode.com/problems/count-square-submatrices-with-all-ones/), Medium)

**Problem:** In a grid of `0` and `1`, count all squares, of every size, that hold only ones. The grid is at most 300 by 300.

**Example:** the grid below gives `15`: 10 squares of side 1, 4 of side 2 and 1 of side 3.

```text
grid          dp
0 1 1 1       0 1 1 1
1 1 1 1       1 1 2 2
0 1 1 1       0 1 2 3      sum of dp = 3 + 6 + 6 = 15
```

**Pattern:** Grid DP

**How to recognize it:** "Count squares of all ones." It is the table of P6 with a different final question.

**Brute force:** Check every square. O(n^5) for a grid of side n when each square is checked cell by cell.

**Key idea:** If `dp[r][c] = 3`, then squares of side 1, 2 and 3 end at this corner. So the cell adds exactly 3 squares. Every square has exactly one bottom-right corner, so the sum counts each square once.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countSquares(vector<vector<int>>& matrix) {
        int total = 0;
        for (int r = 0; r < (int)matrix.size(); r++) {
            for (int c = 0; c < (int)matrix[0].size(); c++) {
                // In the first row and column the value is already right: 0 or 1.
                if (r > 0 && c > 0 && matrix[r][c] == 1)
                    matrix[r][c] = 1 + min({matrix[r - 1][c], matrix[r][c - 1], matrix[r - 1][c - 1]});
                total += matrix[r][c];
            }
        }
        return total;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> grid = {{0, 1, 1, 1}, {1, 1, 1, 1}, {0, 1, 1, 1}};
    assert(solution.countSquares(grid) == 15);
    vector<vector<int>> zero = {{0}};
    assert(solution.countSquares(zero) == 0);
    vector<vector<int>> line = {{1, 1, 1}};  // only squares of side 1
    assert(solution.countSquares(line) == 3);
    vector<vector<int>> holed = {{1, 1, 1}, {1, 0, 1}, {1, 1, 1}};  // the hole kills every bigger square
    assert(solution.countSquares(holed) == 8);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time. O(1) extra space, because the input becomes the table. A 300 by 300 grid has about 9 million squares at most, so `int` is enough.

**Edge cases:** all zeros; one row or one column.

**Follow-up:** "Do not change the input." Use one row and a diagonal variable, as in P6. "Count rectangles instead" is [Count Submatrices With All Ones](https://leetcode.com/problems/count-submatrices-with-all-ones/), which needs a different method.

### P8. Maximum Number of Points with Cost ([LeetCode 1937](https://leetcode.com/problems/maximum-number-of-points-with-cost/), Medium)

**Problem:** Pick one cell in every row of an `m x n` matrix and add their values. For each pair of neighbouring rows with picked columns `p` and `c`, subtract `abs(p - c)`. Return the largest score. Here `m * n <= 10^5` and values are from 0 to 10^5.

**Example:** `[[1,2,3],[1,5,1],[3,1,1]]` gives `9`: pick columns 2, 1, 0. That is `3 + 5 + 3 - 1 - 1`.

**Pattern:** Grid DP, Separate the variables

**How to recognize it:** One pick per row, and a penalty that depends on the two columns. The state is "row and column". The trap is the transition: every column connects to every column.

**Brute force:** `n^m` choices. Plain DP, `new[c] = points[r][c] + max over p of (best[p] - abs(p - c))`, is O(m * n^2). With 2 rows of 50,000 cells, that is billions of steps.

**Key idea:** Remove the `abs` by splitting into two sides.

- For `p <= c`: `best[p] - (c - p) = (best[p] + p) - c`
- For `p >= c`: `best[p] - (p - c) = (best[p] - p) + c`

One pass from the left keeps the running maximum of `best[p] + p`. One pass from the right keeps the running maximum of `best[p] - p`. This is the trick of section 5.

**Dry run:** the last row of the example. Before it, `best = [2, 7, 4]` and the new row is `[3, 1, 1]`.

| Column c | 0 | 1 | 2 |
|---|---|---|---|
| `best[c] + c` | 2 | 8 | 6 |
| From the left: running max, then `- c` | 2 - 0 = 2 | 8 - 1 = 7 | 8 - 2 = 6 |
| `best[c] - c` | 2 | 6 | 2 |
| From the right: running max, then `+ c` | 6 + 0 = 6 | 6 + 1 = 7 | 2 + 2 = 4 |
| Larger of the two sides | 6 | 7 | 6 |
| New `best` (add the row) | 9 | 8 | 7 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    long long maxPoints(vector<vector<int>>& points) {
        int n = points[0].size();
        vector<long long> best(points[0].begin(), points[0].end()), reach(n);
        for (int r = 1; r < (int)points.size(); r++) {
            long long running = LLONG_MIN;  // largest best[p] + p with p <= c
            for (int c = 0; c < n; c++) {
                running = max(running, best[c] + c);
                reach[c] = running - c;
            }
            running = LLONG_MIN;  // largest best[p] - p with p >= c
            for (int c = n - 1; c >= 0; c--) {
                running = max(running, best[c] - c);
                reach[c] = max(reach[c], running + c);
            }
            for (int c = 0; c < n; c++) best[c] = reach[c] + points[r][c];
        }
        return *max_element(best.begin(), best.end());
    }
};

int main() {
    Solution solution;
    vector<vector<int>> points = {{1, 2, 3}, {1, 5, 1}, {3, 1, 1}};
    assert(solution.maxPoints(points) == 9);
    vector<vector<int>> oneRow = {{4, 9, 2}};
    assert(solution.maxPoints(oneRow) == 9);
    vector<vector<int>> oneColumn = {{1}, {2}, {3}};  // no penalty is possible
    assert(solution.maxPoints(oneColumn) == 6);
    vector<vector<int>> farApart = {{10, 0, 0, 0}, {0, 0, 0, 10}};  // pay 3 to take both
    assert(solution.maxPoints(farApart) == 17);
    vector<vector<int>> large(30000, vector<int>(1, 100000));  // the sum passes the int range
    assert(solution.maxPoints(large) == 3000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time, three passes per row. O(n) extra space.

**Edge cases:** one row; one column; the total can reach 10^10, so use `long long`.

**Follow-up:** "The penalty is `3 * abs(p - c)`." Keep running maximums of `best[p] + 3p` and `best[p] - 3p`. A penalty of `(p - c)^2` does not split this way, because it has a `p * c` term. One tool for it is the [convex hull trick](15-dp-optimizations.md).

### P9. Dungeon Game ([LeetCode 174](https://leetcode.com/problems/dungeon-game/), Hard)

**Problem:** A knight walks from the top-left to the bottom-right room, only right or down. Each room adds its value to his health (negative values hurt). He dies if health ever drops to 0 or below. Find the smallest starting health that lets him finish. The grid is at most 200 by 200, and values are from -1000 to 1000.

**Example:**

```text
 -2  -3   3
 -5 -10   1        answer: 7, along right, right, down, down
 10  30  -5
```

With 7 the health goes `5, 2, 5, 6, 1`.

**Pattern:** Grid DP

**How to recognize it:** "Minimum **initial** health" with a rule that must hold at **every** step. The answer for a route depends on its worst moment, not only on its sum.

**Brute force:** Compute the needed health for every path. Exponential time.

**Key idea:** Go backward. Let `need[r][c]` be the smallest health the knight must have when he **enters** room `(r, c)`, before its value counts. He then moves to the neighbour that needs less. Call that `next`.

`need[r][c] = max(1, next - dungeon[r][c])`

The `max` with 1 matters: a big orb does not let him enter a room with zero health. After the princess's room he needs 1. So imagine the value 1 just below that room, and infinity at all other places outside the grid.

**Dry run:** fill from the bottom-right. Each row is filled from right to left.

| Room | Value | next = smaller of below and right | need |
|---|---|---|---|
| (2,2) | -5 | 1 (past the goal) | max(1, 6) = 6 |
| (2,1) | 30 | 6 | max(1, -24) = 1 |
| (2,0) | 10 | 1 | max(1, -9) = 1 |
| (1,2) | 1 | 6 | 5 |
| (1,1) | -10 | min(1, 5) = 1 | 11 |
| (1,0) | -5 | min(1, 11) = 1 | 6 |
| (0,2) | 3 | 5 | 2 |
| (0,1) | -3 | min(11, 2) = 2 | 5 |
| (0,0) | -2 | min(6, 5) = 5 | **7** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int calculateMinimumHP(vector<vector<int>>& dungeon) {
        int m = dungeon.size(), n = dungeon[0].size();
        vector<int> need(n + 1, INT_MAX);  // the extra column is a wall
        need[n - 1] = 1;                   // below the goal: leave it with health 1
        for (int r = m - 1; r >= 0; r--) {
            for (int c = n - 1; c >= 0; c--) {
                int next = min(need[c], need[c + 1]);  // below (old value) or right (new value)
                need[c] = max(1, next - dungeon[r][c]);
            }
        }
        return need[0];
    }
};

int main() {
    Solution solution;
    vector<vector<int>> dungeon = {{-2, -3, 3}, {-5, -10, 1}, {10, 30, -5}};
    assert(solution.calculateMinimumHP(dungeon) == 7);
    vector<vector<int>> empty = {{0}};
    assert(solution.calculateMinimumHP(empty) == 1);
    vector<vector<int>> orb = {{100}};  // he still needs 1 to be alive at the start
    assert(solution.calculateMinimumHP(orb) == 1);
    vector<vector<int>> late = {{-5, 100}};  // a later orb cannot repay an earlier hit
    assert(solution.calculateMinimumHP(late) == 6);
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * n) time and O(n) space. Each cell is computed once, from two neighbours.

**Edge cases:** one room; all rooms positive (answer 1); damage in the first or the last room.

**Follow-up:** "Can you solve it forward?" Not with one number per cell (section 4). You can binary search the starting health. For a fixed start, a forward DP keeps the highest health at each cell, using only cells reached alive. That costs an extra log factor. See [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md).

### P10. Cherry Pickup II ([LeetCode 1463](https://leetcode.com/problems/cherry-pickup-ii/), Hard)

**Problem:** Two robots start in the top row, one in the left corner and one in the right corner. In each step both move down one row, and each shifts its column by -1, 0 or +1, staying inside the grid. They collect the cherries of the cells they visit. A shared cell counts once. Find the largest total. The grid has 2 to 70 rows and columns, with 0 to 100 cherries per cell.

**Example:**

```text
1 0 2
0 5 3        answer: 16 = (1 + 2) + (5 + 3) + (4 + 1)
4 0 1
```

**Pattern:** Grid DP

**How to recognize it:** Two walkers, one grid, rewards taken once, and both walkers advance one row per step. Rows are small (70), which allows a state with two columns.

**Brute force:** Each step has 3 * 3 move pairs, so up to `9^(rows-1)` pairs of paths.

**Key idea:** Both robots are always on the same row. So the state is `(row, a, b)`, where `a` and `b` are their columns. Let `best[a][b]` be the most cherries they can collect from this row down. It is the cherries here plus the best of the 9 states in the next row. Fill from the bottom, so every state is valid and the start is a single state.

**Dry run:** each table below is `best[a][b]`, with `a` as the row of the table.

```text
grid row 2: 4 0 1     grid row 1: 0 5 3     grid row 0: 1 0 2

 4  4  5               4 10  8              11 14 16  <- a=0, b=2 is the start
 4  0  1              10 10 13              14 13 15
 5  1  1               8 13  4              16 15 15
```

For example, in the middle table `a=1, b=2` takes `5 + 3` now. From there it can reach rows 0 to 2 and columns 1 to 2 of the left table, whose best is 5. The total is 13.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int cherryPickup(vector<vector<int>>& grid) {
        int n = grid[0].size();
        vector<vector<int>> below(n, vector<int>(n, 0)), current = below;
        for (int r = (int)grid.size() - 1; r >= 0; r--) {
            for (int a = 0; a < n; a++) {
                for (int b = 0; b < n; b++) {
                    int future = 0;
                    for (int x = max(0, a - 1); x <= min(n - 1, a + 1); x++)
                        for (int y = max(0, b - 1); y <= min(n - 1, b + 1); y++)
                            future = max(future, below[x][y]);
                    int here = grid[r][a] + (a == b ? 0 : grid[r][b]);  // a shared cell counts once
                    current[a][b] = here + future;
                }
            }
            swap(below, current);
        }
        return below[0][n - 1];
    }
};

int main() {
    Solution solution;
    vector<vector<int>> grid = {{1, 0, 2}, {0, 5, 3}, {4, 0, 1}};
    assert(solution.cherryPickup(grid) == 16);
    vector<vector<int>> larger = {{3, 1, 1}, {2, 5, 1}, {1, 5, 5}, {2, 1, 1}};
    assert(solution.cherryPickup(larger) == 24);
    vector<vector<int>> shared = {{0, 0}, {9, 0}};  // both could stand on the 9, it counts once
    assert(solution.cherryPickup(shared) == 9);
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows * cols^2 * 9) time: `rows * cols^2` states with 9 moves each. That is about 3 million steps at the limits. O(cols^2) space for two layers.

**Edge cases:** two columns; both robots on the same cell.

**Follow-up:** "What about three robots?" The state gets a third column and there are 27 move combinations: O(rows * cols^3 * 27). Each added robot multiplies the cost by `3 * cols`.

### P11. Cherry Pickup ([LeetCode 741](https://leetcode.com/problems/cherry-pickup/), Hard)

**Problem:** In an `n x n` grid, `1` is a cherry, `0` is empty and `-1` is a thorn. Walk from the top-left to the bottom-right moving right or down, then walk back moving left or up, never on a thorn. A cherry can be taken once. Return the most cherries, or 0 if the goal cannot be reached. Here `n <= 50`, and the start and the goal are not thorns.

**Example:** `[[0,1,-1],[1,0,-1],[1,1,1]]` gives `5`.

**Pattern:** Grid DP

**How to recognize it:** "Go there and come back" with cherries that disappear. The two trips affect each other. A way back, read in reverse, is a way there. So this is **two walkers** from the start to the goal.

**Brute force:** Try every pair of paths. There are C(2n-2, n-1) paths, and the number of pairs is its square.

**Why greedy fails:** taking the best first trip and then the best second trip can lose.

```text
0 0 1 0       the best single trip takes the whole second row: 4 cherries.
1 1 1 1       The second trip can then add only 1, for a total of 5.
0 1 0 0       Better: one trip takes (1,0), (1,1), (2,1), and the other
0 0 0 0       takes (0,2), (1,2), (1,3). Total 6.
```

**Key idea:** Move both walkers one step at a time. After `k` steps, both have `row + column = k`. So the state is `(k, a, b)` with the two rows, and the columns are `k - a` and `k - b`. Each walker came from the same row (it moved right) or from the row above (it moved down): 4 combinations. If `a == b`, they share a cell, so count it once. A cell can never be taken at two different values of `k`.

**Dry run:** on the example. Only states where both cells exist and are not thorns are listed. `(a, b)` and `(b, a)` have equal values, so each pair appears once.

| k | Open cells | best for rows (a, b) |
|---|---|---|
| 0 | (0,0) | (0,0) = 0 |
| 1 | (0,1), (1,0) | (0,0) = 1, (0,1) = 2, (1,1) = 1 |
| 2 | (1,1), (2,0) | (1,1) = 2, (1,2) = 3, (2,2) = 2 |
| 3 | (2,1) | (2,2) = 4 |
| 4 | (2,2) | (2,2) = **5** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int cherryPickup(vector<vector<int>>& grid) {
        int n = grid.size();
        const int NONE = -1;  // real totals are never negative
        vector<vector<int>> best(n, vector<int>(n, NONE));
        best[0][0] = grid[0][0];
        for (int k = 1; k <= 2 * n - 2; k++) {
            vector<vector<int>> after(n, vector<int>(n, NONE));
            int low = max(0, k - (n - 1)), high = min(n - 1, k);  // rows that exist on step k
            for (int a = low; a <= high; a++) {
                for (int b = low; b <= high; b++) {
                    if (grid[a][k - a] == -1 || grid[b][k - b] == -1) continue;
                    int previous = NONE;
                    for (int x = max(0, a - 1); x <= a; x++)
                        for (int y = max(0, b - 1); y <= b; y++)
                            previous = max(previous, best[x][y]);
                    if (previous == NONE) continue;  // no safe way to get here
                    after[a][b] = previous + grid[a][k - a] + (a == b ? 0 : grid[b][k - b]);
                }
            }
            best = after;
        }
        return max(0, best[n - 1][n - 1]);  // NONE means the goal is unreachable
    }
};

int main() {
    Solution solution;
    vector<vector<int>> grid = {{0, 1, -1}, {1, 0, -1}, {1, 1, 1}};
    assert(solution.cherryPickup(grid) == 5);
    vector<vector<int>> blocked = {{1, 1, -1}, {1, -1, 1}, {-1, 1, 1}};
    assert(solution.cherryPickup(blocked) == 0);  // cherries near the start do not count
    vector<vector<int>> one = {{1}};
    assert(solution.cherryPickup(one) == 1);
    vector<vector<int>> greedyTrap = {{0, 0, 1, 0}, {1, 1, 1, 1}, {0, 1, 0, 0}, {0, 0, 0, 0}};
    assert(solution.cherryPickup(greedyTrap) == 6);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time: `2n - 1` steps, at most `n^2` pairs per step, 4 moves each. O(n^2) space. A state with all four coordinates would cost O(n^4).

**Edge cases:** a 1 by 1 grid; no path at all.

**Follow-up:** "How is this different from P10?" There the walkers share a row. Here they share a step count. In both, one number tells how far both have gone.

## Common pitfalls

1. **Filling the whole first row with 1 when there are obstacles.** Cells after an obstacle cannot be reached. Let the normal rule compute them.
2. **Using 0 outside the grid in a `min` problem.** The missing neighbour can then win, although no path goes through it. Use infinity, or an `if`.
3. **Losing the diagonal in a one-row table.** After `row[c - 1]` is overwritten, it is no longer the diagonal. Save the old value first.
4. **Comparing a `char` grid with a number.** `matrix[r][c] == 1` is never true for the characters `'0'` and `'1'`. Compare with `'1'`.
5. **Returning the side when the question asks for the area.** Maximal Square wants `side * side`.
6. **Planning two walkers one after the other.** The first walker can ruin the second one's options. Put both positions in one state.
7. **Counting a shared cell twice.** Always test whether the two positions are equal.
8. **Filling in the wrong order.** In a backward DP, start from the last row and column. A cell must be final before you read it.

## Practice list

- [ ] [Pascal's Triangle](https://leetcode.com/problems/pascals-triangle/) (LeetCode 118, Easy): add the two cells above.
- [ ] [Maximum Number of Moves in a Grid](https://leetcode.com/problems/maximum-number-of-moves-in-a-grid/) (LeetCode 2684, Medium): fill column by column, from three cells on the left.
- [ ] [Minimum Path Cost in a Grid](https://leetcode.com/problems/minimum-path-cost-in-a-grid/) (LeetCode 2304, Medium): try every column of the previous row.
- [ ] [Maximum Non Negative Product in a Matrix](https://leetcode.com/problems/maximum-non-negative-product-in-a-matrix/) (LeetCode 1594, Medium): keep both the largest and the smallest product.
- [ ] [Maximum Amount of Money Robot Can Earn](https://leetcode.com/problems/maximum-amount-of-money-robot-can-earn/) (LeetCode 3418, Medium): add the number of protections used to the state.
- [ ] [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) (LeetCode 329, Hard): DFS with saved answers, because moves go in four directions.
- [ ] [Minimum Falling Path Sum II](https://leetcode.com/problems/minimum-falling-path-sum-ii/) (LeetCode 1289, Hard): remember the two smallest values of the previous row.
- [ ] [Number of Paths with Max Score](https://leetcode.com/problems/number-of-paths-with-max-score/) (LeetCode 1301, Hard): store the best score and the number of ways together.
- [ ] [Paths in Matrix Whose Sum Is Divisible by K](https://leetcode.com/problems/paths-in-matrix-whose-sum-is-divisible-by-k/) (LeetCode 2435, Hard): add the remainder of the sum to the state.

## Interview questions

<details>
<summary><strong>Q1. How do you know that grid DP applies, and not Dijkstra?</strong></summary>

I check whether a path can return to an earlier cell. With only right and down moves it cannot, so a fixed fill order exists. With four directions there is usually none. Then I use BFS for equal step costs, or Dijkstra for different non-negative costs.

</details>

<details>
<summary><strong>Q2. Why is one row of memory enough, and what do you lose?</strong></summary>

Each row depends only on the previous row and itself. Scanning left to right, `row[c]` still holds the value from above and `row[c - 1]` the value from the left. I lose the older rows. To rebuild the path, I keep the full table or one choice per cell.

</details>

<details>
<summary><strong>Q3. Why does Dungeon Game go from the end to the start?</strong></summary>

Going forward, a route has two numbers: its health change and the starting health it already needs. Which route is better depends on the rooms ahead. Going backward, one number per cell is enough: the health needed on entering it.

</details>

<details>
<summary><strong>Q4. In Cherry Pickup, why do the walkers move at the same time?</strong></summary>

The reward of one path depends on the cells of the other. After `k` moves each, they can only share a cell right now, so one comparison counts it once. It also keeps the state at three numbers, which gives O(n^3).

</details>
