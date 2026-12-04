# Grid Graphs

> **Level:** Beginner · **Priority:** T1 · **Time:** 210 min · **Read first:** [Graphs from zero](01-graph-from-zero.md), [BFS and DFS](02-bfs-and-dfs.md) · **Next:** [BFS shortest path patterns](04-bfs-shortest-path-patterns.md)

A grid is a table of rows and columns, such as a map or an image. If you treat it as a graph, one short search solves a large family of interview problems.

## Quick revision

- A grid is a graph: cells are **nodes**, and shared sides are **edges**. Find neighbors with **direction arrays**.
- Check the bounds **before** you read `grid[nr][nc]`.
- **Flood fill** visits every cell connected to a start cell. DFS and BFS both do it.
- **Mark a cell when you first reach it** (when you push it, or when you enter the call). Then no cell is processed twice.
- **Count islands:** scan all cells. Each time you meet unvisited land, add 1 and flood the island. The total is O(rows x cols).
- Mark visited by **editing the grid**, or with a **visited array** if the input must stay unchanged.
- Recursive DFS can be as deep as the number of cells. On a large grid, use BFS or your own stack.
- **Boundary first:** for "surrounded", "enclosed" or "cannot walk off the grid", flood from the border cells. What you did not reach is enclosed.
- **Reverse thinking:** for "which cells can reach the edge", start at the edge and walk the moves backwards.
- **Nearest of many sources:** put all sources in the BFS queue at the start (multi-source BFS).
- **Same shape:** write each cell relative to the first cell of its island, and store these lists in a set.
- **Change one cell:** give each island a label and a size first. Then try every water cell.
- **Land is added over time:** use Union-Find.

## How to recognize it

Ask these four questions. If all four answers are yes, use grid DFS or BFS.

1. Is the input a table of cells, such as a map, a maze, an image or a board?
2. Does each cell connect only to nearby cells, under a rule you can check for one step?
3. Is the question about **groups**, **reachability** or **nearest distance**: how many, how big, who reaches what, how far?
4. Is it enough to expand each cell once, because reaching it again gives nothing new?

| Words in the problem | What they tell you |
|---|---|
| "connected horizontally or vertically", "4-directionally" | 4 neighbors per cell |
| "diagonal", "8-directionally" | 8 neighbors per cell |
| "island", "region", "group of 1s" | A connected component: the cells that can reach each other |
| "number of islands / regions" | Scan all cells, one flood for each new component |
| "largest area", "size of the region" | The flood returns or counts the number of cells |
| "paint", "fill", "change the color of the connected area" | Flood fill from one cell |
| "perimeter", "sides", "border of the shape" | Look at the 4 neighbors of each cell. Often no search is needed |
| "surrounded", "enclosed", "closed", "walk off the boundary" | Boundary first |
| "can flow to the ocean", "can reach the edge", "which cells can reach X" | Reverse: search from X or from the edge |
| "distance to the nearest gate / zero / land" | Multi-source BFS |
| "same shape", "distinct islands", "translated" | Shape hashing |
| "change at most one 0 to 1" | Label the islands, then try each 0 |
| "after each operation, how many islands" | Union-Find |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "fewest moves" from one cell to another | [BFS shortest path patterns](04-bfs-shortest-path-patterns.md) | It is still a grid graph, but you need BFS levels. DFS does not give shortest paths. |
| Each step or cell has a different cost | [Dijkstra](08-dijkstra.md) | Plain BFS is correct only when every step costs the same. |
| You move only right or down, and want a count or a best sum | [Grid DP](../09-dynamic-programming/03-grid-dp.md) | The moves cannot form a cycle, so you can fill a table in order. |
| A path that may not reuse a cell, such as spelling a word | [Backtracking: constraint search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | "Visited" depends on the current path, so you must unmark cells. |
| Rotate, spiral or transpose the matrix | [Matrix problems](../02-arrays-strings-hashing/05-matrix-problems.md) | Cells are only moved or read in a fixed order. Connections do not matter. |
| Longest strictly increasing path | [Topological sort](06-topological-sort.md) or DFS that saves each answer (memoized) | You need the best length from each cell, not only whether it is reachable. |
| Many merges with questions between them | [Union-Find](07-union-find.md) | A new search after every change repeats too much work. |
| "largest rectangle or square of 1s" | [Grid DP](../09-dynamic-programming/03-grid-dp.md) or a [monotonic stack](../05-core-patterns/12-monotonic-stack.md) | A rectangle is a shape rule. Being connected is not enough. |

```mermaid
flowchart TD
    A["Grid problem"] --> B{"Does the grid get new land over time?"}
    B -->|yes| U["Union-Find"]
    B -->|no| C{"Asks for distance or fewest steps?"}
    C -->|yes| D["BFS, with one or many sources"]
    C -->|no| E{"Depends on the border or an outside place?"}
    E -->|yes| F["Start the search there"]
    E -->|no| G["Scan all cells and flood each component"]
```

## 1. The idea in plain English

Think of a paint program. You click one pixel with the bucket tool. The paint spreads to every pixel of the same color that touches it, then to their neighbors, and so on. It stops at other colors. This is **flood fill**.

Now look at a small map. `1` is land and `0` is water.

```text
        c0  c1  c2
   r0    1   1   0
   r1    0   1   0
   r2    1   0   1
```

An **island** is a group of land cells that you can walk between, one side step at a time. This map has 3 islands: `{(0,0), (0,1), (1,1)}`, `{(2,0)}` and `{(2,2)}`. A pair `(r, c)` means row `r` and column `c`.

Cells that touch only at a corner are **not** connected here. If the problem allowed diagonal steps, `(1,1)` would touch both bottom cells, and the map would have 1 island.

This is a graph. A cell is a **node**, and a legal step between two neighbor cells is an **edge**. An island is a **connected component**: a group of nodes that can all reach each other. There are V = rows x cols nodes. Each has at most 4 neighbors (8 with diagonals), so the number of edges E is at most a constant times V.

DFS and BFS cost O(V + E). So a search over a whole grid is **O(rows x cols)**.

## 2. Direction arrays and bounds checks

Four copied blocks of code, one per neighbor, easily hide a typo. Store the four moves in two arrays and loop over them.

```cpp snippet
const int DR[4] = {-1, 1, 0, 0};  // up, down, left, right
const int DC[4] = {0, 0, -1, 1};

for (int d = 0; d < 4; d++) {
    int nr = r + DR[d], nc = c + DC[d];
    if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;  // outside
    if (grid[nr][nc] != 1) continue;                             // water
    // (nr, nc) is a land neighbor of (r, c)
}
```

The order of the two checks matters. First prove that `(nr, nc)` is inside. Only then read `grid[nr][nc]`.

For 8 directions, use two arrays of length 8: `{-1,-1,-1,0,0,1,1,1}` and `{-1,0,1,-1,1,-1,0,1}`.

Sometimes you want one number for a cell, for example as an index in an array. Use `id = r * cols + c`. To go back, `r = id / cols` and `c = id % cols`. In a grid with 3 columns, cell `(2, 1)` has id 7.

## 3. Flood fill: DFS and BFS

Both searches visit the same cells. Only the order differs.

- **DFS** (depth-first search) follows one path as far as it can, then steps back and tries another. Recursion remembers the way back.
- **BFS** (breadth-first search) uses a queue. It visits cells in order of their distance from the start. Cells at the same distance form one **level**.

Start both at `(0, 0)` on this grid. The numbers show the visiting order, with directions tried as up, down, left, right.

```text
   grid          BFS order     DFS order
   1 1 0         1 3 .         1 6 .
   1 0 0         2 . .         2 . .
   1 1 1         4 5 6         3 4 5
```

The BFS queue, step by step:

| Take from queue | New land neighbors | Queue afterwards | Cells reached |
|---|---|---|---|
| start | (0,0) | (0,0) | 1 |
| (0,0) | (1,0), (0,1) | (1,0), (0,1) | 3 |
| (1,0) | (2,0) | (0,1), (2,0) | 4 |
| (0,1) | none | (2,0) | 4 |
| (2,0) | (2,1) | (2,1) | 5 |
| (2,1) | (2,2) | (2,2) | 6 |
| (2,2) | none | empty | 6 |

[P1](#p1-flood-fill-leetcode-733-easy) and [P4](#p4-max-area-of-island-leetcode-695-medium) show DFS in full, and [P3](#p3-number-of-islands-leetcode-200-medium) shows BFS. Without recursion, use BFS-style code with a stack instead of a queue, as P5 does. It reaches the same cells, but not always in the recursive DFS order. All three need O(rows x cols) extra space in the worst case.

## 4. Marking visited: edit the grid or keep an array

Without a visited mark, two neighbors send you back and forth forever.

- **Edit the grid:** overwrite land with water or a new symbol. The code is short and needs no extra table, but the input is destroyed.
- **Keep a visited array:** `vector<vector<char>> seen(rows, vector<char>(cols, 0))`. The input stays unchanged, at the cost of O(rows x cols) memory.

Ask the interviewer: "May I change the input?" Editing the grid does not make the total space O(1), because the queue or the call stack still grows.

## 5. Boundary-first thinking

Some questions ask about regions that are **enclosed**: no path leads from them to the edge of the grid.

It is hard to see from the middle whether a region is enclosed. It is easy from the edge:

1. Flood from every land cell on the border. Everything reached is **not** enclosed. (P5 draws this.)
2. Every land cell that is still there **is** enclosed.

Why is this exact? A region reaches the edge **exactly when** it contains a border cell. If it contains one, step 1 starts there and floods the whole region. If step 1 reaches a region, the flood started at a border cell of that region, because a flood never leaves its region.

## 6. Reverse thinking from the ocean

Say water flows from a cell to a neighbor that is **not higher**. Which cells can send water to the ocean on the left?

```text
   ocean | 2  3  5  1  4
```

The slow way starts a search at every cell. The reverse way starts at the ocean and walks **uphill**: step to a neighbor that is **not lower**. From `2` you reach `3`, then `5`. The next cell is `1`, which is lower, so you stop. The answer is `2, 3, 5`.

This gives the same set of cells. Take any downhill path from a cell to the ocean and read it backwards: it is an uphill path from the ocean to the cell. The other direction works the same way. So one search from the ocean replaces one search per cell, and O((rows x cols)^2) becomes O(rows x cols).

Use this when **many starts** share **one target** (an ocean, the border, a set of gates). Remember to reverse the movement rule too.

## 7. Shape hashing

Two islands have the same shape if you can slide one onto the other, without turning or flipping it. How do you compare shapes at different places?

Scan the grid row by row. The first cell you meet in an island is its topmost row, leftmost cell. Call it the **anchor**. Write every cell as `(r - anchorRow, c - anchorCol)`.

```text
   1 1 . . .         first island:  anchor (0,0)
   1 . . . .         cells (0,0) (1,0) (0,1)
   . . . 1 1         second island: anchor (2,3)
   . . . 1 .         cells (0,0) (1,0) (0,1)    same shape
```

Collect the cells in DFS order with a fixed direction order. If two islands have the same shape, their anchors match, so DFS visits matching cells in the same order and builds equal lists. If two lists are equal, the cells have the same offsets, so the shapes are equal. Now a `set` of lists counts the different shapes. This is "shape hashing": a shape becomes a key.

## 8. Solved problems

### P1. Flood Fill ([LeetCode 733](https://leetcode.com/problems/flood-fill/), Easy)

**Problem:** You get an image as a grid of colors, a start pixel `(sr, sc)` and a new color. Repaint the start pixel and every pixel connected to it through side neighbors of the same original color.

**Example:** `image = [[1,1,1],[1,1,0],[1,0,1]]`, start `(1,1)`, color `2` gives `[[2,2,2],[2,2,0],[2,0,1]]`. The bottom right `1` touches the area only at a corner.

**Pattern:** Grid DFS or BFS

**How to recognize it:** "Start at one cell" and "spread to connected cells with the same value". This is the definition of flood fill. There is one start, so one search is enough.

**Key idea:** The new color is the visited mark. A repainted pixel no longer has the old color, so the search never enters it again. This fails if the new color **equals** the old color, so return early in that case.

**Dry run:** directions up, down, left, right. A pixel is painted when the call enters it.

| Order | Painted | Reached from | Image rows afterwards |
|---|---|---|---|
| 1 | (1,1) | the start | `111 120 101` |
| 2 | (0,1) | (1,1), up | `121 120 101` |
| 3 | (0,0) | (0,1), left | `221 120 101` |
| 4 | (1,0) | (0,0), down | `221 220 101` |
| 5 | (2,0) | (1,0), down | `221 220 201` |
| 6 | (0,2) | (0,1), right | `222 220 201` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> floodFill(vector<vector<int>>& image, int sr, int sc, int color) {
        int oldColor = image[sr][sc];
        // With equal colors a painted pixel still looks unpainted: endless recursion.
        if (oldColor != color) paint(image, sr, sc, oldColor, color);
        return image;
    }

private:
    void paint(vector<vector<int>>& image, int r, int c, int oldColor, int color) {
        if (r < 0 || r >= (int)image.size() || c < 0 || c >= (int)image[0].size()) return;
        if (image[r][c] != oldColor) return;  // another color, or already painted
        image[r][c] = color;
        paint(image, r - 1, c, oldColor, color);
        paint(image, r + 1, c, oldColor, color);
        paint(image, r, c - 1, oldColor, color);
        paint(image, r, c + 1, oldColor, color);
    }
};

int main() {
    Solution solution;
    vector<vector<int>> image = {{1, 1, 1}, {1, 1, 0}, {1, 0, 1}};
    vector<vector<int>> expected = {{2, 2, 2}, {2, 2, 0}, {2, 0, 1}};
    assert(solution.floodFill(image, 1, 1, 2) == expected);
    vector<vector<int>> same = {{0, 0}, {0, 0}};
    assert(solution.floodFill(same, 0, 0, 0) == (vector<vector<int>>{{0, 0}, {0, 0}}));  // same color
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols) time: each pixel is painted at most once and then makes 4 calls. O(rows x cols) recursion space in the worst case.

### P2. Island Perimeter ([LeetCode 463](https://leetcode.com/problems/island-perimeter/), Easy)

**Problem:** The grid holds 1 for land and 0 for water, and it has exactly one island, with no lakes (water trapped inside it). Each cell is a square of side 1. Return the length of the island's outline.

**Example:** `[[0,1,0,0],[1,1,1,0],[0,1,0,0],[1,1,0,0]]` gives `16`.

**Pattern:** Matrix traversal

**How to recognize it:** The question is about the **sides** of cells, not about which cells are connected. Each side can be judged by looking at one neighbor, so you need no search.

**Key idea:** A land cell has 4 sides. Each pair of land cells that share a side hides 2 of them, one from each cell. To count each pair once, look only **up** and **left**.

**Dry run:** the example has 7 land cells, so 7 x 4 = 28 sides. Rows 0 to 3 add 0, 3, 1 and 2 pairs (up or left), which is 6 pairs. The answer is 28 - 12 = 16.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int islandPerimeter(vector<vector<int>>& grid) {
        int perimeter = 0;
        for (int r = 0; r < (int)grid.size(); r++) {
            for (int c = 0; c < (int)grid[0].size(); c++) {
                if (grid[r][c] == 0) continue;
                perimeter += 4;
                // Only up and left, so that each shared side is found exactly once.
                if (r > 0 && grid[r - 1][c] == 1) perimeter -= 2;
                if (c > 0 && grid[r][c - 1] == 1) perimeter -= 2;
            }
        }
        return perimeter;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> grid = {{0, 1, 0, 0}, {1, 1, 1, 0}, {0, 1, 0, 0}, {1, 1, 0, 0}};
    assert(solution.islandPerimeter(grid) == 16);
    vector<vector<int>> one = {{1}};
    assert(solution.islandPerimeter(one) == 4);
    vector<vector<int>> cup = {{1, 0, 1}, {1, 1, 1}};  // 5 cells, 4 shared sides
    assert(solution.islandPerimeter(cup) == 12);
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols) time, with constant work per cell. O(1) extra space.

### P3. Number of Islands ([LeetCode 200](https://leetcode.com/problems/number-of-islands/), Medium)

**Problem:** The grid holds the characters `'1'` (land) and `'0'` (water). Count the islands, where land connects through sides.

**Example:** rows `110`, `010`, `101` give `3`.

**Pattern:** Grid DFS or BFS

**How to recognize it:** "Number of islands" means "number of connected components". Any question that counts groups of touching cells has this shape.

**Brute force:** From every land cell, search its whole island, find the smallest cell id there, and put that id in a set. The answer is the set size. An island of size s is searched s times, so this can cost O((rows x cols)^2).

**Key idea:** Search each island only once. When the scan meets land that is still there, it is a **new** island. Count it, then sink all of it, so that its other cells are not counted again.

This solution uses BFS, because the grid can have 300 x 300 = 90,000 cells and recursion could go very deep. The DFS version is the same outer loop with a recursive flood, as in P4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        const int DR[4] = {-1, 1, 0, 0};
        const int DC[4] = {0, 0, -1, 1};
        int islands = 0;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] != '1') continue;
                islands++;  // no earlier flood reached this cell
                queue<pair<int, int>> todo;
                todo.push({r, c});
                grid[r][c] = '0';
                while (!todo.empty()) {
                    auto [row, col] = todo.front(); todo.pop();
                    for (int d = 0; d < 4; d++) {
                        int nr = row + DR[d], nc = col + DC[d];
                        if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || grid[nr][nc] != '1') continue;
                        grid[nr][nc] = '0';  // mark now, not when it leaves the queue
                        todo.push({nr, nc});
                    }
                }
            }
        }
        return islands;
    }
};

int solve(const vector<string>& lines) {
    vector<vector<char>> grid;
    for (const string& line : lines) grid.push_back(vector<char>(line.begin(), line.end()));
    return Solution().numIslands(grid);
}

int main() {
    assert(solve({"110", "010", "101"}) == 3);
    assert(solve({"000"}) == 0);
    assert(solve({"111", "101", "111"}) == 1);  // a ring is one island
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols) time. The scan visits each cell once, and each land cell enters a queue at most once. O(rows x cols) space for the queue in the worst case.

**Follow-up:** "The rows arrive one at a time." Run [Union-Find](07-union-find.md) on the previous and current rows only, renaming groups after each row. Keep one count: add 1 for each land cell, subtract 1 for each merge. Memory stays O(cols).

### P4. Max Area of Island ([LeetCode 695](https://leetcode.com/problems/max-area-of-island/), Medium)

**Problem:** The grid holds 1 for land and 0 for water. Return the number of cells in the largest island, or 0 if there is no land.

**Example:** rows `1100`, `1001`, `0111` give `4`. One island has 3 cells (top left). The other has 4 cells.

**Pattern:** Grid DFS or BFS

**How to recognize it:** It is island counting with one change: each flood must report a **number**, and you keep the largest.

**Key idea:** Let the recursive search return the size of the part it explored: 1 for this cell, plus what the four calls return. Water, outside and visited cells return 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxAreaOfIsland(vector<vector<int>>& grid) {
        int best = 0;
        for (int r = 0; r < (int)grid.size(); r++)
            for (int c = 0; c < (int)grid[0].size(); c++)
                best = max(best, area(grid, r, c));  // water returns 0 at once
        return best;
    }

private:
    int area(vector<vector<int>>& grid, int r, int c) {
        if (r < 0 || r >= (int)grid.size() || c < 0 || c >= (int)grid[0].size()) return 0;
        if (grid[r][c] == 0) return 0;
        grid[r][c] = 0;  // count this cell only once
        return 1 + area(grid, r - 1, c) + area(grid, r + 1, c) + area(grid, r, c - 1) + area(grid, r, c + 1);
    }
};

int main() {
    Solution solution;
    vector<vector<int>> grid = {{1, 1, 0, 0}, {1, 0, 0, 1}, {0, 1, 1, 1}};
    assert(solution.maxAreaOfIsland(grid) == 4);
    vector<vector<int>> water = {{0, 0, 0}};
    assert(solution.maxAreaOfIsland(water) == 0);
    vector<vector<int>> ring = {{1, 1, 1}, {1, 0, 1}, {1, 1, 1}};  // two paths to the same cells
    assert(solution.maxAreaOfIsland(ring) == 8);
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols) time, because each land cell is expanded once. O(rows x cols) space for the recursion stack. The limit is 50 x 50, so the depth is at most 2500.

### P5. Number of Enclaves ([LeetCode 1020](https://leetcode.com/problems/number-of-enclaves/), Medium)

**Problem:** In a grid of 1 (land) and 0 (sea), count the land cells from which you cannot walk off the grid by moving only on land.

**Example:** the grid below gives `3`.

**Pattern:** Grid DFS or BFS

**How to recognize it:** "Cannot walk off the boundary" is a question about the edge. Use boundary first.

**Brute force:** From every land cell, search for a border cell. That is O((rows x cols)^2).

**Key idea:** Sink every island that touches the border. All the land that is left is enclosed.

**Dry run:** only `(1,0)` is land on the border, and it has no land neighbor.

```text
   input          after sinking from the border
   0 0 0 0        0 0 0 0
   1 0 1 0        0 0 1 0
   0 1 1 0        0 1 1 0       3 land cells are left
   0 0 0 0        0 0 0 0
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numEnclaves(vector<vector<int>>& grid) {
        int rows = grid.size(), cols = grid[0].size();
        for (int r = 0; r < rows; r++) { sink(grid, r, 0); sink(grid, r, cols - 1); }
        for (int c = 0; c < cols; c++) { sink(grid, 0, c); sink(grid, rows - 1, c); }
        int enclosed = 0;
        for (const auto& row : grid) enclosed += count(row.begin(), row.end(), 1);
        return enclosed;
    }

private:
    void sink(vector<vector<int>>& grid, int startR, int startC) {
        if (grid[startR][startC] != 1) return;  // sea, or sunk by an earlier call
        int rows = grid.size(), cols = grid[0].size();
        const int DR[4] = {-1, 1, 0, 0};  // up, down, left, right
        const int DC[4] = {0, 0, -1, 1};
        vector<pair<int, int>> todo = {{startR, startC}};
        grid[startR][startC] = 0;
        while (!todo.empty()) {
            auto [r, c] = todo.back(); todo.pop_back();
            for (int d = 0; d < 4; d++) {
                int nr = r + DR[d], nc = c + DC[d];
                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;  // outside
                if (grid[nr][nc] != 1) continue;                             // water
                grid[nr][nc] = 0;
                todo.push_back({nr, nc});
            }
        }
    }
};

int main() {
    Solution solution;
    vector<vector<int>> grid = {{0, 0, 0, 0}, {1, 0, 1, 0}, {0, 1, 1, 0}, {0, 0, 0, 0}};
    assert(solution.numEnclaves(grid) == 3);
    vector<vector<int>> one = {{1}};  // a single cell is on the border
    assert(solution.numEnclaves(one) == 0);
    // A bent island that touches the border at one bottom cell.
    vector<vector<int>> bent = {{0, 0, 0, 0, 0}, {0, 1, 1, 1, 0}, {0, 1, 0, 1, 0}, {0, 1, 0, 1, 0}, {0, 0, 0, 1, 0}};
    assert(solution.numEnclaves(bent) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols) time, because each land cell is sunk at most once. O(rows x cols) space for the stack in the worst case. The grid can be 500 x 500, so an explicit stack is safer than recursion.

### P6. Number of Closed Islands ([LeetCode 1254](https://leetcode.com/problems/number-of-closed-islands/), Medium)

**Problem:** Here **0 is land** and 1 is water. A closed island is an island with no cell on the border of the grid. Count the closed islands.

**Example:** the grid below gives `2`.

```text
   1 1 1 1 0       island (0,4),(1,4): on the border, not closed
   1 0 0 1 0       island (1,1),(1,2): closed
   1 1 1 1 1
   1 0 1 1 1       island (3,1): closed
   1 1 1 0 0       island (4,3),(4,4): not closed
```

**Pattern:** Grid DFS or BFS

**How to recognize it:** "Totally surrounded by water" is the same as "does not touch the border". Now the answer counts **islands**, not cells.

**Key idea:** Let each search report whether its island stayed away from the border. One border cell makes the whole island open. You must still visit **all** of the island. If you stop early, the unvisited cells look like a new island later.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int closedIsland(vector<vector<int>>& grid) {
        int closed = 0;
        for (int r = 0; r < (int)grid.size(); r++)
            for (int c = 0; c < (int)grid[0].size(); c++)
                if (grid[r][c] == 0 && explore(grid, r, c)) closed++;
        return closed;
    }

private:
    // Sinks the island of (r, c). Returns true if no cell of it is on the border.
    bool explore(vector<vector<int>>& grid, int r, int c) {
        int rows = grid.size(), cols = grid[0].size();
        grid[r][c] = 1;
        bool closed = r > 0 && r < rows - 1 && c > 0 && c < cols - 1;
        const int DR[4] = {-1, 1, 0, 0};
        const int DC[4] = {0, 0, -1, 1};
        for (int d = 0; d < 4; d++) {
            int nr = r + DR[d], nc = c + DC[d];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || grid[nr][nc] != 0) continue;
            // Not "closed = closed && explore(...)": that skips the call when closed is false.
            if (!explore(grid, nr, nc)) closed = false;
        }
        return closed;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> grid = {{1, 1, 1, 1, 0}, {1, 0, 0, 1, 0}, {1, 1, 1, 1, 1}, {1, 0, 1, 1, 1}, {1, 1, 1, 0, 0}};
    assert(solution.closedIsland(grid) == 2);
    vector<vector<int>> one = {{0}};
    assert(solution.closedIsland(one) == 0);  // on the border
    vector<vector<int>> lateBorder = {{1, 1, 1, 1}, {1, 0, 0, 0}, {1, 1, 1, 1}};  // border found last
    assert(solution.closedIsland(lateBorder) == 0);
    vector<vector<int>> earlyBorder = {{1, 0, 1}, {1, 0, 1}, {1, 1, 1}};  // border found first
    assert(solution.closedIsland(earlyBorder) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols) time, with each land cell explored once. O(rows x cols) recursion space in the worst case (the limit is 100 x 100).

### P7. Count Sub Islands ([LeetCode 1905](https://leetcode.com/problems/count-sub-islands/), Medium)

**Problem:** Two grids of the same size hold 1 (land) and 0 (water). Count the islands of `grid2` whose cells all belong to one island of `grid1`.

**Example:** the answer is `1`.

```text
   grid1        grid2
   1 1 0        1 1 0      top island of grid2: both cells are land in grid1
   0 1 0        0 0 0
   1 0 1        1 1 1      bottom island: (2,1) is water in grid1
```

**Pattern:** Grid DFS or BFS

**How to recognize it:** You count islands of `grid2`. `grid1` only answers yes or no for each cell.

**Key idea:** An island of `grid2` is a sub-island **exactly when** every one of its cells is land in `grid1`. If one island of `grid1` holds them all, each is land there. In the other direction, if all are land in `grid1`, the paths that connect them in `grid2` exist in `grid1` too, so they are in one island. Therefore you never need to find the islands of `grid1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countSubIslands(vector<vector<int>>& grid1, vector<vector<int>>& grid2) {
        int rows = grid2.size(), cols = grid2[0].size();
        const int DR[4] = {-1, 1, 0, 0};
        const int DC[4] = {0, 0, -1, 1};
        int answer = 0;
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid2[r][c] != 1) continue;
                bool covered = true;  // is every cell of this island land in grid1?
                vector<pair<int, int>> todo = {{r, c}};
                grid2[r][c] = 0;
                while (!todo.empty()) {
                    auto [row, col] = todo.back(); todo.pop_back();
                    if (grid1[row][col] == 0) covered = false;  // no break: finish the island
                    for (int d = 0; d < 4; d++) {
                        int nr = row + DR[d], nc = col + DC[d];
                        if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || grid2[nr][nc] != 1) continue;
                        grid2[nr][nc] = 0;
                        todo.push_back({nr, nc});
                    }
                }
                if (covered) answer++;
            }
        }
        return answer;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> big = {{1, 1, 0}, {0, 1, 0}, {1, 0, 1}};
    vector<vector<int>> small = {{1, 1, 0}, {0, 0, 0}, {1, 1, 1}};
    assert(solution.countSubIslands(big, small) == 1);
    vector<vector<int>> water1 = {{0}}, water2 = {{0}};
    assert(solution.countSubIslands(water1, water2) == 0);
    vector<vector<int>> gap = {{1, 0, 1}}, bridge = {{1, 1, 1}};  // two islands of grid1 and a gap
    assert(solution.countSubIslands(gap, bridge) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols) time. O(rows x cols) space for the stack in the worst case.

### P8. Surrounded Regions ([LeetCode 130](https://leetcode.com/problems/surrounded-regions/), Medium)

**Problem:** A board holds `'X'` and `'O'`. Change to `'X'` every region of `'O'` that has no cell on the edge of the board. Change the board in place.

**Example:** see the first and last boards below.

**Pattern:** Grid DFS or BFS

**How to recognize it:** "Surrounded" regions must be changed, and a region on the edge is never surrounded. Boundary first again.

**Key idea:** You may learn late that a region touches the edge. So mark the **safe** cells first, with a third symbol `#`. Then one pass finishes the job.

**Dry run:**

```text
   input         mark # from the edge      O becomes X, # becomes O
   X O X X X     X # X X X                 X O X X X
   X O X O X     X # X O X                 X O X X X
   X X X O X     X X X O X                 X X X X X
   X O X X X     X # X X X                 X O X X X
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void solve(vector<vector<char>>& board) {
        int rows = board.size(), cols = board[0].size();
        for (int r = 0; r < rows; r++) { markSafe(board, r, 0); markSafe(board, r, cols - 1); }
        for (int c = 0; c < cols; c++) { markSafe(board, 0, c); markSafe(board, rows - 1, c); }
        for (auto& row : board) {
            for (char& cell : row) {
                if (cell == 'O') cell = 'X';       // never reached from the edge
                else if (cell == '#') cell = 'O';  // "else", so one cell changes only once
            }
        }
    }

private:
    void markSafe(vector<vector<char>>& board, int startR, int startC) {
        if (board[startR][startC] != 'O') return;
        int rows = board.size(), cols = board[0].size();
        const int DR[4] = {-1, 1, 0, 0};
        const int DC[4] = {0, 0, -1, 1};
        vector<pair<int, int>> todo = {{startR, startC}};
        board[startR][startC] = '#';
        while (!todo.empty()) {
            auto [r, c] = todo.back(); todo.pop_back();
            for (int d = 0; d < 4; d++) {
                int nr = r + DR[d], nc = c + DC[d];
                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || board[nr][nc] != 'O') continue;
                board[nr][nc] = '#';
                todo.push_back({nr, nc});
            }
        }
    }
};

vector<vector<char>> make(const vector<string>& lines) {
    vector<vector<char>> board;
    for (const string& line : lines) board.push_back(vector<char>(line.begin(), line.end()));
    return board;
}

vector<vector<char>> run(const vector<string>& lines) {
    auto board = make(lines);
    Solution().solve(board);
    return board;
}

int main() {
    assert(run({"XOXXX", "XOXOX", "XXXOX", "XOXXX"}) == make({"XOXXX", "XOXXX", "XXXXX", "XOXXX"}));
    assert(run({"O"}) == make({"O"}));
    // (1,1) and (2,2) touch only at a corner, so (1,1) is captured and the edge cell stays.
    assert(run({"XXX", "XOX", "XXO"}) == make({"XXX", "XXX", "XXO"}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols) time, because each cell is marked at most once. O(rows x cols) space for the stack.

### P9. Pacific Atlantic Water Flow ([LeetCode 417](https://leetcode.com/problems/pacific-atlantic-water-flow/), Medium)

**Problem:** Each cell has a height. Water flows to a side neighbor of lower or equal height. The Pacific touches the top and left edges, and the Atlantic touches the bottom and right edges. List the cells whose water can reach **both** oceans.

**Example:** `heights = [[1,2,3],[8,9,4],[7,6,5]]` gives all cells except `(0,0)` and `(0,1)`.

**Pattern:** Grid DFS or BFS, Reverse the process

**How to recognize it:** "Which cells can reach the edge" asks the same question for every cell, with one shared target. Search backwards from the target.

**Brute force:** Search downhill from each cell until you meet both oceans. O((rows x cols)^2).

**Key idea:** Start at all cells of one ocean's edges and climb to neighbors that are **equal or higher**. Do this once per ocean. A cell reached by both searches is in the answer.

**Dry run:**

The Pacific search climbs to every cell. The Atlantic search climbs to 8 and 9, but never down to 1 or 2.

```text
   heights     Pacific     Atlantic    both (*)
   1 2 3       P P P       . . A       . . *
   8 9 4       P P P       A A A       * * *
   7 6 5       P P P       A A A       * * *
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> pacificAtlantic(vector<vector<int>>& heights) {
        int rows = heights.size(), cols = heights[0].size();
        vector<pair<int, int>> topLeft, bottomRight;
        for (int r = 0; r < rows; r++) { topLeft.push_back({r, 0}); bottomRight.push_back({r, cols - 1}); }
        for (int c = 0; c < cols; c++) { topLeft.push_back({0, c}); bottomRight.push_back({rows - 1, c}); }
        auto pacific = climb(heights, topLeft);
        auto atlantic = climb(heights, bottomRight);
        vector<vector<int>> both;
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                if (pacific[r][c] && atlantic[r][c]) both.push_back({r, c});
        return both;
    }

private:
    vector<vector<char>> climb(const vector<vector<int>>& heights, vector<pair<int, int>> todo) {
        int rows = heights.size(), cols = heights[0].size();
        const int DR[4] = {-1, 1, 0, 0};
        const int DC[4] = {0, 0, -1, 1};
        vector<vector<char>> seen(rows, vector<char>(cols, 0));
        for (auto [r, c] : todo) seen[r][c] = 1;  // a corner is listed twice, which is harmless
        while (!todo.empty()) {
            auto [r, c] = todo.back(); todo.pop_back();
            for (int d = 0; d < 4; d++) {
                int nr = r + DR[d], nc = c + DC[d];
                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || seen[nr][nc]) continue;
                if (heights[nr][nc] < heights[r][c]) continue;  // water cannot flow from there to here
                seen[nr][nc] = 1;
                todo.push_back({nr, nc});
            }
        }
        return seen;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> spiral = {{1, 2, 3}, {8, 9, 4}, {7, 6, 5}};
    vector<vector<int>> expected = {{0, 2}, {1, 0}, {1, 1}, {1, 2}, {2, 0}, {2, 1}, {2, 2}};
    assert(solution.pacificAtlantic(spiral) == expected);
    vector<vector<int>> one = {{7}};
    assert(solution.pacificAtlantic(one) == (vector<vector<int>>{{0, 0}}));
    vector<vector<int>> flat = {{5, 5}, {5, 5}};  // equal heights let water move both ways
    assert(solution.pacificAtlantic(flat).size() == 4);
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols) time, because each of the two searches reaches each cell at most once. O(rows x cols) space for the two `seen` tables and the stack.

### P10. Walls and Gates ([LeetCode 286](https://leetcode.com/problems/walls-and-gates/), Medium, Premium)

**Problem:** A grid holds -1 (wall), 0 (gate) and 2147483647 (empty room). Write into each empty room the number of side steps to its nearest gate, never crossing a wall. A room that no gate can reach keeps its value.

**Example:** `E` is an empty room.

```text
   input           output
   E -1  0         2 -1  0
   E  E  E         1  2  1
   0 -1  E         0 -1  2
```

**Pattern:** Multi-source BFS

**How to recognize it:** "Distance to the **nearest** gate" for **every** room, with steps of equal cost. There are many possible sources.

**Brute force:** A BFS from each empty room until it meets a gate. O((rows x cols)^2).

**Key idea:** Search from the gates, not from the rooms. Put **all** gates in the queue first. BFS then spreads from all of them level by level, so the first time a room is reached is by its nearest gate. See [BFS shortest path patterns](04-bfs-shortest-path-patterns.md).

**Dry run:**

| Distance | Rooms that get it |
|---|---|
| 0 | the gates (0,2) and (2,0) |
| 1 | (1,2) from (0,2), and (1,0) from (2,0) |
| 2 | (2,2) and (1,1) from (1,2), and (0,0) from (1,0) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void wallsAndGates(vector<vector<int>>& rooms) {
        int rows = rooms.size(), cols = rooms[0].size();
        queue<pair<int, int>> todo;
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                if (rooms[r][c] == 0) todo.push({r, c});  // every gate starts at distance 0
        const int DR[4] = {-1, 1, 0, 0};
        const int DC[4] = {0, 0, -1, 1};
        while (!todo.empty()) {
            auto [r, c] = todo.front(); todo.pop();
            for (int d = 0; d < 4; d++) {
                int nr = r + DR[d], nc = c + DC[d];
                // Only an untouched room. Walls, gates and filled rooms all hold another value.
                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || rooms[nr][nc] != INT_MAX) continue;
                rooms[nr][nc] = rooms[r][c] + 1;
                todo.push({nr, nc});
            }
        }
    }
};

int main() {
    Solution solution;
    const int E = INT_MAX;
    vector<vector<int>> rooms = {{E, -1, 0}, {E, E, E}, {0, -1, E}};
    solution.wallsAndGates(rooms);
    assert(rooms == (vector<vector<int>>{{2, -1, 0}, {1, 2, 1}, {0, -1, 2}}));
    vector<vector<int>> blocked = {{0, -1, E}};
    solution.wallsAndGates(blocked);
    assert(blocked == (vector<vector<int>>{{0, -1, E}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols) time, because each cell enters the queue at most once. O(rows x cols) space for the queue.

### P11. Number of Distinct Islands ([LeetCode 694](https://leetcode.com/problems/number-of-distinct-islands/), Medium, Premium)

**Problem:** In a grid of 1 (land) and 0 (water), count the different island shapes. Two islands have the same shape if sliding one gives the other. Turning and flipping are not allowed.

**Example:** the grid below has 3 islands and `2` shapes.

```text
   1 1 0 1 1
   1 0 0 0 1
   0 0 0 0 0
   1 1 0 0 0
   1 0 0 0 0
```

**Pattern:** Grid DFS or BFS, Hashing

**How to recognize it:** "Distinct" islands, "same if translated". You must turn each island into a key that ignores its position.

**Key idea:** Store each cell **relative to the anchor** (section 7), and put the lists in a set.

**Dry run:** directions up, down, left, right.

| Anchor | Cells in DFS order | Offsets from the anchor | Shapes in the set |
|---|---|---|---|
| (0,0) | (0,0) (1,0) (0,1) | (0,0) (1,0) (0,1) | 1 |
| (0,3) | (0,3) (0,4) (1,4) | (0,0) (0,1) (1,1) | 2 |
| (3,0) | (3,0) (4,0) (3,1) | (0,0) (1,0) (0,1) | 2, seen before |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numDistinctIslands(vector<vector<int>>& grid) {
        set<vector<pair<int, int>>> shapes;
        for (int r = 0; r < (int)grid.size(); r++) {
            for (int c = 0; c < (int)grid[0].size(); c++) {
                if (grid[r][c] != 1) continue;
                vector<pair<int, int>> shape;
                collect(grid, r, c, r, c, shape);  // (r, c) is the anchor
                shapes.insert(shape);
            }
        }
        return shapes.size();
    }

private:
    void collect(vector<vector<int>>& grid, int r, int c, int anchorR, int anchorC, vector<pair<int, int>>& shape) {
        if (r < 0 || r >= (int)grid.size() || c < 0 || c >= (int)grid[0].size() || grid[r][c] != 1) return;
        grid[r][c] = 0;
        shape.push_back({r - anchorR, c - anchorC});  // the column offset can be negative
        // The order must be the same for every island.
        collect(grid, r - 1, c, anchorR, anchorC, shape);
        collect(grid, r + 1, c, anchorR, anchorC, shape);
        collect(grid, r, c - 1, anchorR, anchorC, shape);
        collect(grid, r, c + 1, anchorR, anchorC, shape);
    }
};

int main() {
    Solution solution;
    vector<vector<int>> grid = {{1, 1, 0, 1, 1}, {1, 0, 0, 0, 1}, {0, 0, 0, 0, 0}, {1, 1, 0, 0, 0}, {1, 0, 0, 0, 0}};
    assert(solution.numDistinctIslands(grid) == 2);
    vector<vector<int>> water = {{0, 0}};
    assert(solution.numDistinctIslands(water) == 0);
    vector<vector<int>> mirrored = {{1, 1, 0, 1, 1}, {1, 0, 0, 0, 1}};  // a flip is a new shape
    assert(solution.numDistinctIslands(mirrored) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(rows x cols x log(rows x cols)) time: each set insert makes O(log k) comparisons for k shapes, and each reads at most the whole list. O(rows x cols) space.

**Follow-up:** "Now turned and flipped islands count as the same" ([LeetCode 711](https://leetcode.com/problems/number-of-distinct-islands-ii/), Premium). Build all 8 turned and flipped versions of the offsets. Sort each one, shift it so that its first cell is `(0,0)`, and use the smallest list as the key.

### P12. Making A Large Island ([LeetCode 827](https://leetcode.com/problems/making-a-large-island/), Hard)

**Problem:** In an n x n grid of 1 (land) and 0 (water), you may turn at most one 0 into 1. Return the largest island size you can get.

**Example:** rows `110`, `001`, `101` give `5`. Filling `(0,2)` joins two islands of size 2.

**Pattern:** Grid DFS or BFS

**How to recognize it:** "Change at most one cell" and measure islands. Trying every change with a new search is too slow, so prepare the islands once.

**Brute force:** For each 0, fill it and search again. Up to n^2 zeros times O(n^2) is O(n^4).

**Key idea:** First pass: give each island its own **label** and record its area. Second pass: a filled water cell makes an island of size 1 plus the areas of the **different** labels around it. Labels start at 2, because 0 and 1 are taken.

**Dry run:**

```text
   grid       labels
   1 1 0      2 2 0
   0 0 1      0 0 3       area[2] = 2, area[3] = 2, area[4] = 1
   1 0 1      4 0 3
```

| Water cell | Different labels around it | Size if filled |
|---|---|---|
| (0,2) | 2, 3 | 1 + 2 + 2 = 5 |
| (1,0) | 2, 4 | 1 + 2 + 1 = 4 |
| (1,1) | 2, 3 | 1 + 2 + 2 = 5 |
| (2,1) | 4, 3 | 1 + 1 + 2 = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    const int DR[4] = {-1, 1, 0, 0};
    const int DC[4] = {0, 0, -1, 1};

public:
    int largestIsland(vector<vector<int>>& grid) {
        int n = grid.size();
        vector<int> area = {0, 0};  // area[label]; the first two entries are unused
        for (int r = 0; r < n; r++)
            for (int c = 0; c < n; c++)
                if (grid[r][c] == 1) area.push_back(paint(grid, r, c, area.size()));
        int best = *max_element(area.begin(), area.end());  // the answer if no 0 helps
        for (int r = 0; r < n; r++) {
            for (int c = 0; c < n; c++) {
                if (grid[r][c] != 0) continue;
                int total = 1;
                vector<int> used;  // at most 4 labels
                for (int d = 0; d < 4; d++) {
                    int nr = r + DR[d], nc = c + DC[d];
                    if (nr < 0 || nr >= n || nc < 0 || nc >= n || grid[nr][nc] == 0) continue;
                    int label = grid[nr][nc];
                    if (find(used.begin(), used.end(), label) != used.end()) continue;  // same island twice
                    used.push_back(label);
                    total += area[label];
                }
                best = max(best, total);
            }
        }
        return best;
    }

private:
    // Writes the label on the whole island and returns its area.
    int paint(vector<vector<int>>& grid, int startR, int startC, int label) {
        int n = grid.size(), size = 0;
        vector<pair<int, int>> todo = {{startR, startC}};
        grid[startR][startC] = label;
        while (!todo.empty()) {
            auto [r, c] = todo.back(); todo.pop_back();
            size++;
            for (int d = 0; d < 4; d++) {
                int nr = r + DR[d], nc = c + DC[d];
                if (nr < 0 || nr >= n || nc < 0 || nc >= n || grid[nr][nc] != 1) continue;
                grid[nr][nc] = label;
                todo.push_back({nr, nc});
            }
        }
        return size;
    }
};

int largest(vector<vector<int>> grid) { return Solution().largestIsland(grid); }

int main() {
    assert(largest({{1, 1, 0}, {0, 0, 1}, {1, 0, 1}}) == 5);
    assert(largest({{1, 0}, {0, 1}}) == 3);
    assert(largest({{1, 1}, {1, 0}}) == 4);  // one island on two sides: 7 would be wrong
    assert(largest({{1, 1}, {1, 1}}) == 4);  // no water at all
    assert(largest({{0, 0}, {0, 0}}) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time: each land cell is painted once, and each water cell looks at 4 neighbors. O(n^2) space for the area list and the stack.

### P13. Number of Islands II ([LeetCode 305](https://leetcode.com/problems/number-of-islands-ii/), Hard, Premium)

**Problem:** An m x n grid starts as all water. Each position `(r, c)` in a list turns that cell into land. A position may repeat. Return the number of islands after each operation.

**Example:** `m = 3`, `n = 3`, positions `(0,0), (0,1), (1,2), (2,1), (1,1)` give `[1,1,2,3,1]`.

**Pattern:** Union-Find

**How to recognize it:** Land is **added over time**, and you must answer after **every** addition. Islands only appear and merge. They never split. That is what [Union-Find](07-union-find.md) is for.

**Brute force:** Count the islands again after each of the k operations. O(k x m x n).

**Key idea:** Union-Find keeps groups, with `find` (which group is this cell in?) and `unite` (merge two groups). A new land cell starts as its own island, so add 1. Then unite it with each land neighbor. Each merge of two **different** groups removes 1.

**Dry run:**

| Added | Count with the new cell alone | Merges with | Islands |
|---|---|---|---|
| (0,0) | 1 | none | 1 |
| (0,1) | 2 | (0,0) | 1 |
| (1,2) | 2 | none | 2 |
| (2,1) | 3 | none | 3 |
| (1,1) | 4 | (0,1), (2,1), (1,2) | 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct UnionFind {
    vector<int> parent, groupSize;  // parent -1: still water
    int groups = 0;

    UnionFind(int cells) : parent(cells, -1), groupSize(cells, 0) {}

    void add(int x) { parent[x] = x; groupSize[x] = 1; groups++; }

    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];  // shortens the path
            x = parent[x];
        }
        return x;
    }

    void unite(int a, int b) {
        a = find(a);
        b = find(b);
        if (a == b) return;  // already one island
        if (groupSize[a] < groupSize[b]) swap(a, b);
        parent[b] = a;       // smaller under larger
        groupSize[a] += groupSize[b];
        groups--;
    }
};

class Solution {
public:
    vector<int> numIslands2(int m, int n, vector<vector<int>>& positions) {
        UnionFind islands(m * n);
        const int DR[4] = {-1, 1, 0, 0};
        const int DC[4] = {0, 0, -1, 1};
        vector<int> answer;
        for (const auto& position : positions) {
            int r = position[0], c = position[1], id = r * n + c;
            if (islands.parent[id] == -1) {  // a repeated position changes nothing
                islands.add(id);
                for (int d = 0; d < 4; d++) {
                    int nr = r + DR[d], nc = c + DC[d];
                    if (nr < 0 || nr >= m || nc < 0 || nc >= n) continue;
                    int other = nr * n + nc;
                    if (islands.parent[other] != -1) islands.unite(id, other);
                }
            }
            answer.push_back(islands.groups);
        }
        return answer;
    }
};

vector<int> solve(int m, int n, vector<vector<int>> positions) {
    return Solution().numIslands2(m, n, positions);
}

int main() {
    assert(solve(3, 3, {{0, 0}, {0, 1}, {1, 2}, {2, 1}, {1, 1}}) == (vector<int>{1, 1, 2, 3, 1}));
    assert(solve(1, 1, {{0, 0}}) == (vector<int>{1}));
    assert(solve(1, 3, {{0, 0}, {0, 0}}) == (vector<int>{1, 1}));  // repeated position
    // neighboring ids (2 and 3), but not neighbor cells
    assert(solve(2, 3, {{0, 2}, {1, 0}}) == (vector<int>{1, 2}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m x n + k x a) time for k operations. The m x n is for creating the arrays. Here `a` is the cost of one Union-Find operation, which is almost constant with path shortening and union by size. O(m x n) space, plus the answer.

**Follow-up:** "The grid is huge and k is small." Store only land cells, in hash maps, with `long long` ids because `r * n + c` can overflow `int`. Memory is O(k), and a lookup is O(1) on average.

## Common pitfalls

1. **Reading before the bounds check.** `grid[nr][nc] == 1 && nr >= 0` reads outside the grid first. Put the four bound tests before the read.
2. **Mixing up rows and columns.** `r` goes up to `rows`, `c` up to `cols`. The cell id is `r * cols + c`, not `r * rows + c`. Test with a grid that is not square.
3. **Marking on removal.** If you mark a cell only when it leaves the queue, several neighbors can push it first. Mark it when you push it.
4. **Flood fill with equal colors.** If the new color equals the old one, a repainted cell still looks unvisited. Return early, or use a visited array.
5. **Comparing characters with numbers.** In a `char` grid, `grid[r][c] == 1` is false for `'1'`. Write `'1'`.
6. **Stopping a flood early.** `ok = ok && explore(...)` or a `break` leaves cells unvisited, and the scan counts them as another island. Finish the island, then judge it.
7. **Recording moves without the step back.** If your shape key is the list of DFS moves, add a mark for each return. Without it, the shapes with rows `11`, `10` and rows `10`, `11` both give "down, right". Relative cells avoid the problem.

## Practice list

- [ ] [Battleships in a Board](https://leetcode.com/problems/battleships-in-a-board/) (LeetCode 419, Medium): count only the first cell of each ship, by looking up and left.
- [ ] [Maximum Number of Fish in a Grid](https://leetcode.com/problems/maximum-number-of-fish-in-a-grid/) (LeetCode 2658, Medium): the flood returns a sum.
- [ ] [Coloring A Border](https://leetcode.com/problems/coloring-a-border/) (LeetCode 1034, Medium): find the region first, then repaint its border cells.
- [ ] [Minesweeper](https://leetcode.com/problems/minesweeper/) (LeetCode 529, Medium): 8 directions, and spread only from cells with no mine around them.
- [ ] [Detect Cycles in 2D Grid](https://leetcode.com/problems/detect-cycles-in-2d-grid/) (LeetCode 1559, Medium): a visited neighbor that is not your parent means a cycle.
- [ ] [As Far from Land as Possible](https://leetcode.com/problems/as-far-from-land-as-possible/) (LeetCode 1162, Medium): all land cells start the BFS.
- [ ] [Last Day Where You Can Still Cross](https://leetcode.com/problems/last-day-where-you-can-still-cross/) (LeetCode 1970, Hard): binary search the day, or add land in reverse order with Union-Find.

## Interview questions

<details>
<summary><strong>Q1. DFS or BFS for counting islands?</strong></summary>

Both visit each cell once, so both are O(rows x cols). Recursive DFS is the shortest to write, but its depth can reach the number of cells. On a large grid I use BFS or my own stack. If the question asks for fewest steps, it must be BFS.

</details>

<details>
<summary><strong>Q2. There is a flood inside two nested loops. Why is the total still O(rows x cols)?</strong></summary>

The loops look at each cell once. A flood only expands cells that are not yet marked, and it marks them. So over the whole run each cell is expanded at most once, and each expansion checks 4 neighbors.

</details>

<details>
<summary><strong>Q3. In Pacific Atlantic, why is the search from the ocean correct?</strong></summary>

A downhill path from a cell to the ocean, read backwards, is an uphill path from the ocean to that cell. The reverse is also true. So the reversed search reaches exactly the cells that can drain into that ocean. I only have to flip the height comparison.

</details>

<details>
<summary><strong>Q4. Now land can also be removed. What changes?</strong></summary>

Plain Union-Find cannot split a group. If there are only removals and they are known in advance, I process them backwards, so they become additions. If additions and removals are mixed, I need a more advanced structure, or a new search after each change if the grid is small.

</details>
