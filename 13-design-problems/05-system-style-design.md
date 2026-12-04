# System-Style Design Problems

> **Level:** Advanced · **Priority:** T2 · **Time:** 240 min · **Read first:** [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md), [Trie](../07-trees/13-trie.md) · **Next:** [Concurrency basics](06-concurrency-basics.md)

A system-style design problem asks you to write a small system, such as a game or a news feed, as a class. You learn to turn the story into operations and data.

## Quick revision

- List every **operation** first. Choose data structures after that.
- For each one ask: "What can I keep ready, so that the answer is cheap?"
- If you store one fact in two structures, **every update must change both**.
- **Win check in O(1):** keep one counter for each row, column and diagonal.
- **Snake:** a deque holds the body in order. A hash set answers "is this cell taken?". Remove the tail before you check for a collision.
- **"Highest or lowest, and values change":** use an ordered set, or a heap with **lazy deletion** (skip outdated entries at the top).
- **Feed of newest items from many lists:** merge them with a heap (k-way merge).
- **Cursor in a text:** two stacks, one for each side of the cursor.
- **Paths or prefixes:** a trie (a tree with one edge for each next name or character).
- **"Add to all" or "multiply all":** do not touch the elements. Keep one global transform and apply it when you read.
- **Sliding window log limiter:** a queue of accepted times. Exact, but up to `limit` times per user.
- **Token bucket limiter:** tokens that refill with time. Little memory, and it allows bursts.
- **Free space or gaps** (allocator, exam room): keep intervals in order. Split on take, merge on return.
- Hash operations are O(1) **on average**.

## How to recognize it

Ask these. If all answers are yes, use this chapter.

1. Must you write a **class with several methods**, called many times in any order?
2. Must the object **remember** something between calls?
3. Does the story describe a small real system: a game, an app, a store, a device?
4. Is the main difficulty **keeping data ready**, so that no method scans everything?

Then match each need:

| Words in the problem | What to use | Solved here |
|---|---|---|
| "a fixed number of slots of each type" | One counter per type | P1 |
| "return the winner after each move" | A counter for each line | P2 |
| "at most N requests in any window of T seconds" | Queue of accepted times | P3 |
| "allow bursts", "refill at a steady rate" | Token bucket | P4 |
| "the body moves", "grows when it eats" | Deque plus hash set | P5 |
| "all records between two times" | Ordered map keyed by time, `lower_bound` | P6 |
| "change a rating", "return the best of a group" | Ordered set per group | P7 |
| "the 10 most recent from people you follow" | K-way merge with a heap | P8 |
| "leftmost block of free units", "free all by id" | Ordered map of free intervals | P9 |
| "as far as possible from the others" | Ordered set of gaps | P10 |
| "cursor", "backspace", "move left k times" | Two stacks | P11 |
| "paths like `/a/b/c`", "list a folder" | Trie with one edge per name | P12 |
| "after each typed character, the top 3" | Trie with a saved top list | P13 |
| "add to all", "multiply all", "get one element" | Global transform | P14 |
| "a cell holds a formula that uses other cells" | Dependency graph | [Section 4](#4-spreadsheet-cells-and-formulas) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A cache with a capacity that evicts the least recently or least frequently used key | [LRU and LFU cache](01-lru-and-lfu-cache.md) | It needs a hash map plus linked lists. |
| A stack or queue with an extra rule, such as "get the minimum in O(1)" | [Stack and queue design](02-stack-and-queue-design.md) | The whole problem is about one container. |
| Only `next()` and `hasNext()` | [Iterators](03-iterators.md) | The skill is pausing a traversal and resuming it. |
| "Insert, delete and get a random element in O(1)" | [Hashing and randomized design](04-hashing-and-randomized-design.md) | The need for random choice decides the structure. |
| Methods called from several threads, or "print in this order" | [Concurrency basics](06-concurrency-basics.md) | The difficulty is safe sharing, not data choice. |
| Updates and queries on **parts** of an array | [Segment tree with lazy propagation](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md) | A global transform needs updates that touch everything. |
| "The median of a stream" | [Two heaps](../05-core-patterns/15-two-heaps.md) | You need the middle, not the best. |
| "Design this service for millions of users on many servers" | A system design round | It is about machines and networks, not about running code. |

## 1. The idea in plain English

A coffee shop keeps the things for common orders within reach. In a design problem, the methods are the orders. The member variables are what you keep within reach.

A class must support `vote(name)` and `leader()`, which returns the name with the most votes.

```text
Plan A: keep a list of all votes.
        vote() is O(1). leader() counts the whole list every time.
Plan B: keep a count per name, and also remember the current leader.
        vote() adds 1, then compares that name with the leader. leader() is O(1).

vote("ann")   counts {ann:1}          leader ann
vote("bob")   counts {ann:1, bob:1}   leader ann   (a tie keeps the old leader)
vote("bob")   counts {ann:1, bob:2}   leader bob
```

Plan B does a little work on each write, so that reads are cheap. It works because counts only rise. If votes could be removed, one saved leader would not be enough.

## 2. How to list operations and data

Say these steps out loud before you write code.

1. **Write each method** with its input and output.
2. **Ask about limits.** How many calls? Which method is called most?
3. **Ask about rules.** Ties, missing keys, a full system, timestamps that repeat.
4. **Name the question** each method asks about the data. Pick a structure that answers it.
5. **Check every update.** It must keep all structures correct.
6. **State each cost.** If a method is too slow, move work to another one.

Example for a news feed:

| Method | Question it asks | Data |
|---|---|---|
| `postTweet(user, tweet)` | Where do I add it? | A list of tweets per user, oldest first |
| `follow`, `unfollow` | Add or remove one pair fast | A hash set of followed users per user |
| `getNewsFeed(user)` | Newest 10 across several lists | A heap that merges the lists |

### The toolbox

`n` is the number of stored items.

| You need to | Use | Cost |
|---|---|---|
| Find by key | `unordered_map`, `unordered_set` | O(1) on average, O(n) worst case |
| Get the smallest or largest while items change | `set` or `map` | O(log n) |
| Get only the best, and old entries may stay inside | `priority_queue` with lazy deletion | O(log m) per push or pop, where m counts all entries, outdated ones too |
| Find the next key at or after x | `set::lower_bound` | O(log n) |
| Add new items and drop the oldest | `deque` or `queue` | O(1) |
| Edit in the middle, near a moving cursor | Two stacks, or `list` with an iterator | O(1) per character |
| Search by prefix or by path | Trie | O(length of the key) steps |
| Change all elements at once | A global transform | O(1) per change |

## 3. Rate limiters

A **rate limiter** decides whether to accept a request, so that one user cannot send too many. There are four common designs.

The simplest is a **fixed window counter**: count requests per block of time. Its flaw, with a limit of 3 per 10 seconds:

```text
time:       0 ................ 9 | 10 ............... 19
requests:                    xxx | xxx
block count:                   3 |   3      both blocks are legal
```

Six requests pass in about one second, which is twice the limit.

| Design | Stores per user | What it guarantees | Weakness |
|---|---|---|---|
| Fixed window counter | One count, one block number | At most `limit` per block | Up to `2 * limit` around a block border |
| Sliding window log (P3) | Up to `limit` timestamps | At most `limit` in **any** window, exactly | Memory grows with `limit` |
| Sliding window counter | Two counts: this block and the last one | A close estimate | Not exact |
| Token bucket (P4) | Token amount, last update time | A burst up to `capacity`, then a steady rate | Not a strict "N per window" rule |

The **sliding window counter** estimates the count in the last window. With 10-second blocks, 6 requests in the last block, 2 in this one and 3 seconds gone, 7 seconds of the old block are still in the window: `6 * 7 / 10 + 2 = 6.2`. It assumes the old requests were spread evenly.

## 4. Spreadsheet: cells and formulas

A **formula cell** computes its value from other cells.

```text
set A1 = 5
set B1 = A1 + 2      B1 shows 7
set A1 = 10          B1 now shows 12
set A1 = B1 + 1      must be rejected: A1 needs B1, and B1 needs A1 (a cycle)
```

Draw an arrow from each formula cell to each cell it uses: the **dependency graph**. A **cycle** is a path of arrows back to its start.

Store only the cells that were set, in a hash map. A missing cell is 0. There are two ways to keep formulas correct:

- **Compute on read** (used below): evaluate when someone asks. A write only checks for a cycle, but a read may visit many cells.
- **Update on write:** keep, for each cell, the list of cells that use it. After a change, recompute its direct and indirect users in [topological order](../08-graphs/06-topological-sort.md). Reading is cheap.

A **memo** (saved answers) matters. Without it, `B = A + A`, `C = B + B`, and so on doubles the work at every cell.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// A term is an unsigned number ("7") or a cell name ("B12"). Values must fit in long long.
class Spreadsheet {
    struct Cell { long long value; string x, y; };  // formula cell when x is not empty
    unordered_map<string, Cell> cells;

    bool reaches(const string& from, const string& target, unordered_set<string>& seen) const {
        if (from == target) return true;
        if (!seen.insert(from).second) return false;  // already searched, nothing found there
        auto it = cells.find(from);
        if (it == cells.end() || it->second.x.empty()) return false;
        return reaches(it->second.x, target, seen) || reaches(it->second.y, target, seen);
    }
    long long evaluate(const string& term, unordered_map<string, long long>& memo) const {
        if (isdigit((unsigned char)term[0])) return stoll(term);
        auto it = cells.find(term);
        if (it == cells.end()) return 0;
        if (it->second.x.empty()) return it->second.value;
        auto known = memo.find(term);
        if (known != memo.end()) return known->second;
        long long result = evaluate(it->second.x, memo) + evaluate(it->second.y, memo);
        return memo[term] = result;
    }

public:
    void setCell(const string& name, long long value) { cells[name] = {value, "", ""}; }
    void resetCell(const string& name) { cells.erase(name); }
    bool setFormula(const string& name, const string& x, const string& y) {  // name = x + y
        unordered_set<string> seen;
        if (reaches(x, name, seen) || reaches(y, name, seen)) return false;  // would make a cycle
        cells[name] = {0, x, y};
        return true;
    }
    long long getValue(const string& term) const {
        unordered_map<string, long long> memo;  // fresh each time, because cells may have changed
        return evaluate(term, memo);
    }
};

int main() {
    Spreadsheet sheet;
    assert(sheet.getValue("C3") == 0);  // never set
    sheet.setCell("A1", 5);
    assert(sheet.setFormula("B1", "A1", "2"));
    assert(sheet.getValue("B1") == 7);

    sheet.setCell("A1", 10);
    assert(sheet.getValue("B1") == 12);  // the formula follows the change
    assert(!sheet.setFormula("A1", "B1", "1"));  // cycle
    assert(sheet.setFormula("C1", "B1", "B1"));
    assert(sheet.getValue("C1") == 24);
    sheet.resetCell("A1");
    assert(sheet.getValue("C1") == 4);  // B1 = 0 + 2
    cout << "All tests passed\n";
}
```

With `v` reachable cells, `getValue` and the cycle check take O(v) average hash operations and up to v nested calls.

## 5. Solved problems

### P1. Design Parking System ([LeetCode 1603](https://leetcode.com/problems/design-parking-system/), Easy)

**Problem:** A car park has a fixed number of big, medium and small slots. `addCar(carType)` (1 = big, 2 = medium, 3 = small) takes a slot of that type, or returns `false` if none is free.

**Example:** With 1 big, 1 medium and 0 small slots, `addCar(1)`, `addCar(2)`, `addCar(3)`, `addCar(1)` give `true, true, false, false`.

**Pattern:** Design: data structure

**How to recognize it:** Slots of one type are all the same, and nobody asks which slot a car got. So you only need **how many** are free.

**Key idea:** Keep one counter for each type. Take one only if it is above 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ParkingSystem {
    int freeSlots[3];

public:
    ParkingSystem(int big, int medium, int small) : freeSlots{big, medium, small} {}

    bool addCar(int carType) {
        if (freeSlots[carType - 1] == 0) return false;
        freeSlots[carType - 1]--;
        return true;
    }
};

int main() {
    ParkingSystem lot(1, 1, 0);
    assert(lot.addCar(1));
    assert(lot.addCar(2));
    assert(!lot.addCar(3));
    assert(!lot.addCar(1));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time per call and O(1) space, because there are always three counters.

### P2. Design Tic-Tac-Toe ([LeetCode 348](https://leetcode.com/problems/design-tic-tac-toe/), Medium, Premium)

**Problem:** Two players mark cells of an `n x n` board. After each valid move, return the player's id (1 or 2) if it completes a row, column or diagonal, else 0. No moves follow a win.

**Example:** `n = 3`. In the seven moves of the dry run below, only the last one returns 1: player 1 fills row 2.

**Pattern:** Design: data structure

**How to recognize it:** "Return the winner after **each** move". A move changes at most 4 lines: its row, its column and the two diagonals.

**Brute force:** Check every line after each move: O(n^2).

**Key idea:** Keep one number per line. Player 1 adds `+1` and player 2 adds `-1`. A player wins exactly when a line reaches `n` or `-n`. n cells of one player give that total. In the other direction, each cell adds only 1 or -1, so a size of n needs n cells with the same sign.

**Dry run:** `n = 3`. Only counters that the move touches are shown.

| Move (row, col, player) | Row | Column | Diagonal | Anti-diagonal | Result |
|---|---|---|---|---|---|
| (0,0,1) | r0 = 1 | c0 = 1 | 1 | | 0 |
| (0,2,2) | r0 = 0 | c2 = -1 | | -1 | 0 |
| (2,2,1) | r2 = 1 | c2 = 0 | 2 | | 0 |
| (1,1,2) | r1 = -1 | c1 = -1 | 1 | -2 | 0 |
| (2,0,1) | r2 = 2 | c0 = 2 | | -1 | 0 |
| (1,0,2) | r1 = -2 | c0 = 1 | | | 0 |
| (2,1,1) | **r2 = 3** | c1 = 0 | | | **1** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class TicTacToe {
    int n;
    vector<int> rows, cols;
    int diagonal = 0, antiDiagonal = 0;

public:
    TicTacToe(int n) : n(n), rows(n, 0), cols(n, 0) {}

    int move(int row, int col, int player) {
        int mark = player == 1 ? 1 : -1;
        rows[row] += mark;
        cols[col] += mark;
        if (row == col) diagonal += mark;
        if (row + col == n - 1) antiDiagonal += mark;
        bool won = abs(rows[row]) == n || abs(cols[col]) == n ||
                   abs(diagonal) == n || abs(antiDiagonal) == n;
        return won ? player : 0;
    }
};

int main() {
    TicTacToe game(3);
    assert(game.move(0, 0, 1) == 0);
    assert(game.move(0, 2, 2) == 0);
    assert(game.move(2, 2, 1) == 0);
    assert(game.move(1, 1, 2) == 0);
    assert(game.move(2, 0, 1) == 0);
    assert(game.move(1, 0, 2) == 0);
    assert(game.move(2, 1, 1) == 1);  // row 2

    TicTacToe anti(3);  // anti-diagonal win
    assert(anti.move(1, 1, 2) == 0);
    assert(anti.move(0, 2, 2) == 0);
    assert(anti.move(2, 0, 2) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time per move. O(n) space for the row and column counters.

**Follow-up:** "What if there are k players?" Keep a counter per line **per player**.

### P3. Sliding window log rate limiter (Classic, Easy)

**Problem:** `allow(user, now)` accepts a request if the user had fewer than `limit` accepted requests in `(now - window, now]`. Times never go backwards, `limit >= 0` and `window >= 1`.

**Example:** `limit = 3`, `window = 10`: times 1, 2, 3 pass, 4 fails, and 11 passes because time 1 is now too old.

**Pattern:** Design: data structure, Queue simulation

**How to recognize it:** "At most N in **any** window of T". Old events leave in the order in which they came. That is a queue.

**Key idea:** Store the accepted times of each user in a queue. First drop the times at the front that are `<= now - window`. The queue length is then the count you need.

**Dry run:** `limit = 3`, `window = 10`, one user.

| now | Drop times <= now - 10 | Queue before decision | Accept? | Queue after |
|---|---|---|---|---|
| 1 | none | [] | yes | [1] |
| 2 | none | [1] | yes | [1,2] |
| 3 | none | [1,2] | yes | [1,2,3] |
| 4 | none | [1,2,3] | no | [1,2,3] |
| 11 | 1 | [2,3] | yes | [2,3,11] |
| 12 | 2 | [3,11] | yes | [3,11,12] |
| 12 | none | [3,11,12] | no | [3,11,12] |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SlidingWindowLimiter {
    int limit;
    long long window;
    unordered_map<string, deque<long long>> accepted;  // user -> accepted times, oldest first

public:
    SlidingWindowLimiter(int limit, long long window) : limit(limit), window(window) {}

    bool allow(const string& user, long long now) {
        deque<long long>& times = accepted[user];
        while (!times.empty() && times.front() <= now - window) times.pop_front();
        if ((int)times.size() >= limit) return false;
        times.push_back(now);
        return true;
    }
};

int main() {
    SlidingWindowLimiter limiter(3, 10);
    assert(limiter.allow("ann", 1));
    assert(limiter.allow("ann", 2));
    assert(limiter.allow("ann", 3));
    assert(!limiter.allow("ann", 4));
    assert(limiter.allow("bob", 4));  // separate queues
    assert(limiter.allow("ann", 11));  // time 1 left the window
    assert(limiter.allow("ann", 12));
    assert(!limiter.allow("ann", 12));
    assert(!SlidingWindowLimiter(0, 5).allow("ann", 1));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) amortized time per call on average: each time is added once and removed once. ("Amortized" means averaged over many calls.) O(limit) space per user.

### P4. Token bucket rate limiter (Classic, Medium)

**Problem:** A bucket holds up to `capacity` tokens and starts full. It gains one token every `msPerToken` milliseconds. A request of size `cost` passes only if it can remove that many tokens. Limits: `1 <= capacity, msPerToken <= 10^6`, `cost >= 1`, and times from 0 to 10^15 that never go backwards.

**Example:** `capacity = 3`, `msPerToken = 10`: three requests at time 0 pass and a fourth fails. At time 10, one more passes.

**Pattern:** Design: data structure, Simulation

**How to recognize it:** "Allow a **burst**, but limit the **average** rate." You only need to know how full the bucket is.

**Key idea:** Refill **lazily**: only when a request comes, add what dripped in since the last call. To avoid fractions, count in small **units**. One token is `msPerToken` units, and each millisecond adds 1 unit.

**Dry run:** `capacity = 3`, `msPerToken = 10`, so the bucket holds at most 30 units.

| now | Elapsed | Units after refill | Request cost in units | Accept? | Units left |
|---|---|---|---|---|---|
| 0, three times | 0 | 30, 20, 10 | 10 | yes each time | 0 |
| 0 | 0 | 0 | 10 | no | 0 |
| 5 | 5 | 5 (half a token) | 10 | no | 5 |
| 10 | 5 | 10 | 10 | yes | 0 |
| 100 | 90 | min(30, 90) = 30 | 30 (cost 3) | yes | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class TokenBucket {
    long long msPerToken, maxUnits, units, lastTime;

public:
    TokenBucket(int capacity, int msPerToken, long long now = 0)
        : msPerToken(msPerToken), maxUnits((long long)capacity * msPerToken),
          units(maxUnits), lastTime(now) {}

    bool allow(long long now, int cost = 1) {
        units = min(maxUnits, units + (now - lastTime));
        lastTime = now;
        long long needed = cost * msPerToken;
        if (units < needed) return false;
        units -= needed;
        return true;
    }
};

int main() {
    TokenBucket bucket(3, 10);
    assert(bucket.allow(0) && bucket.allow(0) && bucket.allow(0));
    assert(!bucket.allow(0));
    assert(!bucket.allow(5));  // only half a token
    assert(bucket.allow(10));  // the two halves add up
    assert(bucket.allow(100, 3));  // a long wait fills it, but only up to 3
    assert(!bucket.allow(100));
    assert(!bucket.allow(1000, 4));  // above capacity
    assert(bucket.allow(1000, 3));  // the failed call took nothing
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time per call and O(1) space per bucket.

**Follow-up:** "How many can pass in L milliseconds?" At most `capacity + L / msPerToken`.

### P5. Design Snake Game ([LeetCode 353](https://leetcode.com/problems/design-snake-game/), Medium, Premium)

**Problem:** A snake of length 1 starts at `(0,0)` on a `height x width` screen. `move("U"/"D"/"L"/"R")` moves its head one cell. Eating the next food from the list `food` (as `[row, col]`) grows it by 1. Return the score (food eaten), or -1 if the head leaves the screen or hits the body.

**Example:** `width = 3`, `height = 2`, `food = [[1,2],[0,1]]`, moves `R, D, R, U, L, U` give `0, 0, 1, 1, 2, -1`.

**Pattern:** Design: data structure, Deque

**How to recognize it:** The body gains cells at one end and loses them at the other: a **deque** (a queue open at both ends). "Does the head hit the body?" needs a hash set.

**Key idea:** On a normal move the tail leaves **first**, and then the head enters. So moving into the old tail cell is allowed. When the snake eats, the tail stays.

**Dry run:** the body is written head first.

| Move | New head | Food? | Body after | Score |
|---|---|---|---|---|
| R | (0,1) | no, next is (1,2) | (0,1) | 0 |
| D | (1,1) | no | (1,1) | 0 |
| R | (1,2) | yes | (1,2) (1,1) | 1 |
| U | (0,2) | no, next is (0,1) | (0,2) (1,2) | 1 |
| L | (0,1) | yes | (0,1) (0,2) (1,2) | 2 |
| U | (-1,1) | wall | | -1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SnakeGame {
    int width, height, eaten = 0;
    vector<vector<int>> food;
    deque<pair<int, int>> body;  // front = head, back = tail
    unordered_set<int> taken;  // row * width + col of every body cell

public:
    SnakeGame(int width, int height, vector<vector<int>>& food)
        : width(width), height(height), food(food), body{{0, 0}}, taken{0} {}

    int move(string direction) {
        int row = body.front().first, col = body.front().second;
        if (direction == "U") row--;
        else if (direction == "D") row++;
        else if (direction == "L") col--;
        else col++;
        if (row < 0 || row >= height || col < 0 || col >= width) return -1;

        if (eaten < (int)food.size() && food[eaten][0] == row && food[eaten][1] == col) {
            eaten++;
        } else {
            taken.erase(body.back().first * width + body.back().second);  // tail leaves first
            body.pop_back();
        }
        if (!taken.insert(row * width + col).second) return -1;  // the cell is still in use
        body.push_front({row, col});
        return eaten;
    }
};

int main() {
    vector<vector<int>> food = {{1, 2}, {0, 1}};
    SnakeGame game(3, 2, food);
    assert(game.move("R") == 0);
    assert(game.move("D") == 0);
    assert(game.move("R") == 1);
    assert(game.move("U") == 1);
    assert(game.move("L") == 2);
    assert(game.move("U") == -1);

    vector<vector<int>> square = {{0, 1}, {1, 1}, {1, 0}};  // length 4
    SnakeGame loop(3, 3, square);
    loop.move("R"), loop.move("D"), loop.move("L");
    assert(loop.move("U") == 3);  // the tail is leaving that cell

    vector<vector<int>> five = {{0, 1}, {0, 2}, {1, 2}, {1, 1}};  // length 5
    SnakeGame bite(3, 3, five);
    bite.move("R"), bite.move("R"), bite.move("D");
    assert(bite.move("L") == 4);
    assert(bite.move("U") == -1);  // only (0,0) is freed, (0,1) is still body
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) per move on average (hash set). The constructor is O(f) for f food items, and so is the space.

### P6. Design Log Storage System ([LeetCode 635](https://leetcode.com/problems/design-log-storage-system/), Medium, Premium)

**Problem:** Store logs as `(id, timestamp)`, with timestamps such as `"2017:01:01:23:59:59"`. `retrieve(start, end, granularity)` returns the ids from `start` to `end` inclusive, comparing only down to the given unit (`"Year"` to `"Second"`).

**Example:** Logs 1 = `2017:01:01:23:59:59`, 2 = `2017:01:01:22:59:59`, 3 = `2016:01:01:00:00:00`. The range `2016:01:01:01:01:01` to `2017:01:01:23:00:00` gives all three for `"Year"`, but only 2 and 1 for `"Hour"`.

**Pattern:** Design: data structure, Ordered set

**How to recognize it:** "All records **between** two points" needs sorted order. New records keep arriving, so use an ordered map and not a sorted array.

**Key idea:** The fields go from large to small and are zero-padded, so **text order is time order**. A granularity means "compare the first `len` characters": 4 for Year, then 7, 10, 13, 16, 19. `lower_bound` of the cut `start` finds the first log, because a prefix sorts before every longer text that begins with it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class LogSystem {
    multimap<string, int> logs;  // timestamp -> id, always in time order

public:
    void put(int id, string timestamp) { logs.insert({timestamp, id}); }

    vector<int> retrieve(string start, string end, string granularity) {
        static const unordered_map<string, int> prefixLength = {
            {"Year", 4}, {"Month", 7},   {"Day", 10},
            {"Hour", 13}, {"Minute", 16}, {"Second", 19}};
        int len = prefixLength.at(granularity);
        string from = start.substr(0, len), to = end.substr(0, len);
        vector<int> ids;
        for (auto it = logs.lower_bound(from);
             it != logs.end() && it->first.substr(0, len) <= to; ++it)
            ids.push_back(it->second);
        return ids;  // in time order
    }
};

int main() {
    LogSystem system;
    system.put(1, "2017:01:01:23:59:59");
    system.put(2, "2017:01:01:22:59:59");
    system.put(3, "2016:01:01:00:00:00");
    string start = "2016:01:01:01:01:01", end = "2017:01:01:23:00:00";
    assert((system.retrieve(start, end, "Year") == vector<int>{3, 2, 1}));
    assert((system.retrieve(start, end, "Hour") == vector<int>{2, 1}));
    assert((system.retrieve(start, end, "Second") == vector<int>{2}));  // 23:59:59 is too late
    cout << "All tests passed\n";
}
```

**Complexity:** `put` is O(log n). `retrieve` is O(log n + k) for k returned logs, since timestamps have a fixed length. O(n) space.

### P7. Design a Food Rating System ([LeetCode 2353](https://leetcode.com/problems/design-a-food-rating-system/), Medium)

**Problem:** Each food has a unique name, a cuisine and a rating. `changeRating(food, newRating)` updates one food. `highestRated(cuisine)` returns its best food, and on a tie the name that comes first in dictionary order.

**Example:** Japanese foods miso 12, sushi 8 and ramen 14: the best is `ramen`. After sushi changes to 16, the best is `sushi`.

**Pattern:** Design: data structure, Ordered set

**How to recognize it:** "Best of a group" plus "ratings **change**". A single saved maximum breaks when the top food drops. You need the whole group in order.

**Key idea:** Map each food to its data, and each cuisine to an ordered set of `(-rating, name)`. The minus sign puts the highest rating first, and ties sort by name. To change a rating, erase the **old** pair and insert the new one.

**Dry run:** the Japanese set.

| Operation | Set, best first |
|---|---|
| start | (-14,ramen) (-12,miso) (-8,sushi) |
| changeRating(sushi, 16) | (-16,sushi) (-14,ramen) (-12,miso) |
| changeRating(ramen, 16) | (-16,ramen) (-16,sushi) (-12,miso) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FoodRatings {
    struct Info { string cuisine; int rating; };
    unordered_map<string, Info> info;  // food -> its data
    unordered_map<string, set<pair<int, string>>> ranked;  // cuisine -> (-rating, food)

public:
    FoodRatings(vector<string>& foods, vector<string>& cuisines, vector<int>& ratings) {
        for (int i = 0; i < (int)foods.size(); i++) {
            info[foods[i]] = {cuisines[i], ratings[i]};
            ranked[cuisines[i]].insert({-ratings[i], foods[i]});
        }
    }

    void changeRating(string food, int newRating) {
        Info& item = info.at(food);
        set<pair<int, string>>& group = ranked.at(item.cuisine);
        group.erase({-item.rating, food});
        group.insert({-newRating, food});
        item.rating = newRating;
    }

    string highestRated(string cuisine) { return ranked.at(cuisine).begin()->second; }
};

int main() {
    vector<string> foods = {"miso", "sushi", "ramen", "bulgogi"};
    vector<string> cuisines = {"japanese", "japanese", "japanese", "korean"};
    vector<int> ratings = {12, 8, 14, 7};
    FoodRatings system(foods, cuisines, ratings);
    assert(system.highestRated("japanese") == "ramen");
    system.changeRating("sushi", 16);
    assert(system.highestRated("japanese") == "sushi");
    system.changeRating("ramen", 16);
    assert(system.highestRated("japanese") == "ramen");  // tie: smaller name
    system.changeRating("ramen", 1);  // the leader drops
    assert(system.highestRated("japanese") == "sushi");
    assert(system.highestRated("korean") == "bulgogi");
    cout << "All tests passed\n";
}
```

**Complexity:** Names have at most 10 characters. Building is O(n log n), `changeRating` O(log n) and `highestRated` O(1), all on average because of the hash maps. O(n) space.

**Follow-up:** "Use a heap." Push each new rating. In `highestRated`, pop while the top entry is outdated.

### P8. Design Twitter ([LeetCode 355](https://leetcode.com/problems/design-twitter/), Medium)

**Problem:** Support `postTweet`, `follow`, `unfollow` and `getNewsFeed(user)`: the ids of the 10 newest tweets by the user and the people they follow, newest first. Ids are unique, and nobody follows themselves.

**Example:** User 1 posts 5 and follows user 2. User 2 posts 6: the feed of user 1 is `[6, 5]`. Then user 2 posts 8 and user 1 posts 9: it is `[9, 8, 6, 5]`.

**Pattern:** Design: data structure, K-way merge

**How to recognize it:** Each user's tweets arrive in time order, so this is a [k-way merge](../05-core-patterns/16-k-way-merge.md) of sorted lists.

**Brute force:** Sort all T tweets of all followed users to keep 10: O(T log T).

**Key idea:** Stamp each tweet with a counter, because tweet ids do not tell the time. Put the newest tweet of each author in a max-heap. Pop the top, then push the next older tweet of the same author. Stop after 10.

**Dry run:** the last feed of the example. Tweets 5, 6, 8 and 9 were posted at times 0 to 3.

| Step | Heap, as tweet(time) | Popped | Pushed | Feed |
|---|---|---|---|---|
| 1 | 9(3), 8(2) | 9 | 5(0) | 9 |
| 2 | 8(2), 5(0) | 8 | 6(1) | 9, 8 |
| 3 | 6(1), 5(0) | 6 | none | 9, 8, 6 |
| 4 | 5(0) | 5 | none | 9, 8, 6, 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Twitter {
    int clock = 0;
    unordered_map<int, vector<pair<int, int>>> tweets;  // author -> (time, id), oldest first
    unordered_map<int, unordered_set<int>> following;

public:
    void postTweet(int userId, int tweetId) { tweets[userId].push_back({clock++, tweetId}); }

    vector<int> getNewsFeed(int userId) {
        priority_queue<tuple<int, int, int>> newest;  // (time, author, position)
        auto offer = [&](int author) {
            auto it = tweets.find(author);  // find() does not create empty entries
            if (it != tweets.end())
                newest.push({it->second.back().first, author, (int)it->second.size() - 1});
        };
        offer(userId);
        auto followed = following.find(userId);
        if (followed != following.end())
            for (int author : followed->second) offer(author);

        vector<int> feed;
        while (!newest.empty() && feed.size() < 10) {
            auto [when, author, position] = newest.top();
            newest.pop();
            const vector<pair<int, int>>& posts = tweets.at(author);
            feed.push_back(posts[position].second);
            if (position > 0) newest.push({posts[position - 1].first, author, position - 1});
        }
        return feed;
    }

    void follow(int followerId, int followeeId) { following[followerId].insert(followeeId); }
    void unfollow(int followerId, int followeeId) { following[followerId].erase(followeeId); }
};

int main() {
    Twitter app;
    app.postTweet(1, 5);
    app.follow(1, 2);
    app.postTweet(2, 6);
    assert((app.getNewsFeed(1) == vector<int>{6, 5}));
    app.postTweet(2, 8), app.postTweet(1, 9);
    assert((app.getNewsFeed(1) == vector<int>{9, 8, 6, 5}));
    app.unfollow(1, 2);
    app.unfollow(1, 3);  // never followed: nothing happens
    assert((app.getNewsFeed(1) == vector<int>{9, 5}));
    for (int id = 100; id < 112; id++) app.postTweet(2, id);
    app.follow(1, 2);
    assert((app.getNewsFeed(1) == vector<int>{111, 110, 109, 108, 107, 106, 105, 104, 103, 102}));
    cout << "All tests passed\n";
}
```

**Complexity:** With f followed users, `getNewsFeed` is O((f + 10) log(f + 1)) plus O(f) average hash lookups. The other methods are O(1) amortized on average. Space is O(tweets + follow pairs).

**Follow-up:** "Reads far outnumber posts." **Push** each new id into every follower's ready feed. A user with millions of followers then makes one post very costly.

### P9. Design Memory Allocator ([LeetCode 2502](https://leetcode.com/problems/design-memory-allocator/), Medium)

**Problem:** Memory has `n` units. `allocate(size, mID)` marks the leftmost run of `size` free units with `mID` and returns its start, or -1. `freeMemory(mID)` frees all units with that id and returns how many.

**Example:** With `n = 10`, three calls `allocate(1, id)` for ids 1, 2, 3 return 0, 1, 2. After `freeMemory(2)`, `allocate(3, 4)` returns 3, because the hole at 1 is too small.

**Pattern:** Design: data structure, Memory allocation

**How to recognize it:** "Leftmost block of free units" and "give it back later". The state is a set of free intervals.

**Brute force:** Scan an array of n units on every call: O(n). It passes here, because `n` and the calls are at most 1000.

**Key idea:** Keep a map of free intervals, start to length. Take the left part of the first one that is long enough. When freeing, **merge** each block with the neighbors that touch it, or two free halves never serve one large request.

**Dry run:** `n = 10`. The free map is written as `start:length`.

| Call | Returns | Free map after |
|---|---|---|
| allocate(1,1), (1,2), (1,3) | 0, 1, 2 | 3:7 |
| freeMemory(2) | 1 | 1:1, 3:7 |
| allocate(3,4) | 3 | 1:1, 6:4 |
| allocate(1,1) twice | 1, 6 | 7:3 |
| freeMemory(1) frees units 0, 1, 6 | 3 | 0:2, 6:4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Allocator {
    map<int, int> freeBlocks;  // start -> length, no two touch
    unordered_map<int, vector<pair<int, int>>> owned;  // mID -> its (start, length) blocks

    void release(int start, int length) {
        auto after = freeBlocks.lower_bound(start);
        if (after != freeBlocks.end() && start + length == after->first) {
            length += after->second;  // swallow the right neighbor
            after = freeBlocks.erase(after);
        }
        if (after != freeBlocks.begin()) {
            auto before = prev(after);
            if (before->first + before->second == start) {
                before->second += length;  // join the left neighbor
                return;
            }
        }
        freeBlocks[start] = length;
    }

public:
    Allocator(int n) { freeBlocks[0] = n; }

    int allocate(int size, int mID) {
        for (auto it = freeBlocks.begin(); it != freeBlocks.end(); ++it) {
            if (it->second < size) continue;
            int start = it->first, rest = it->second - size;
            freeBlocks.erase(it);
            if (rest > 0) freeBlocks[start + size] = rest;
            owned[mID].push_back({start, size});
            return start;  // leave at once: "it" is no longer valid
        }
        return -1;
    }

    int freeMemory(int mID) {
        int total = 0;
        for (auto [start, length] : owned[mID]) {
            release(start, length);
            total += length;
        }
        owned.erase(mID);
        return total;
    }
};

int main() {
    Allocator memory(10);
    assert(memory.allocate(1, 1) == 0 && memory.allocate(1, 2) == 1);
    assert(memory.allocate(1, 3) == 2);
    assert(memory.freeMemory(2) == 1);
    assert(memory.allocate(3, 4) == 3);
    assert(memory.allocate(1, 1) == 1 && memory.allocate(1, 1) == 6);
    assert(memory.freeMemory(1) == 3);
    assert(memory.allocate(10, 2) == -1);
    assert(memory.freeMemory(7) == 0);  // unknown id
    assert(memory.freeMemory(3) == 1 && memory.freeMemory(4) == 3);
    assert(memory.allocate(10, 5) == 0);  // every piece merged back
    cout << "All tests passed\n";
}
```

**Complexity:** With F free intervals, `allocate` is O(F). `freeMemory` for b blocks is O(b log(F + b)), plus an average O(1) lookup. Space is O(F + blocks).

**Follow-up:** "`allocate` must be faster." Store longest free runs in a [segment tree with lazy propagation](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md), as one call changes a whole block.

### P10. Exam Room ([LeetCode 855](https://leetcode.com/problems/exam-room/), Medium)

**Problem:** Seats are numbered 0 to `n - 1`, with `n` up to 10^9. `seat()` picks the seat farthest from the closest student (lowest number on a tie, 0 if the room is empty), and is only called when a seat is free. `leave(p)` frees seat `p`.

**Example:** With `n = 10`, four calls to `seat()` give 0, 9, 4, 2.

**Pattern:** Design: data structure, Ordered set

**How to recognize it:** `n` is huge but calls are few (at most 10^4). So store the students, or the **gaps** between them. "Best gap, while gaps change" means an ordered set.

**Brute force:** Walk over all gaps between sorted students in each `seat()`: O(s) for s students.

**Key idea:** A gap is a pair `(l, r)` of neighboring students, with fake ones at `-1` and `n`. Its best distance is `r` at the left end (sit at 0), `n - 1 - l` at the right end (sit at `n - 1`), else `(r - l) / 2` (sit in the middle). Order the gaps by (largest distance, smallest `l`). Sitting splits a gap, and leaving joins two.

**Dry run:** `n = 10`. Gaps are written `(l,r):distance`, best first. Gaps with distance 0 are left out.

| Call | Seat | Gaps after |
|---|---|---|
| start | | (-1,10):10 |
| seat | 0 | (0,10):9 |
| seat | 9 | (0,9):4 |
| seat | 4 | (0,4):2, (4,9):2 |
| seat | 2 | (4,9):2, (0,2):1, (2,4):1 |
| leave(4) | | (2,9):3, (0,2):1 |
| seat | 5 | (5,9):2, (0,2):1, (2,5):1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ExamRoom {
    int n;
    set<int> taken;
    set<tuple<int, int, int>> gaps;  // (-distance, l, r): the best gap is first

    tuple<int, int, int> gap(int l, int r) const {
        int distance = l == -1 ? r : r == n ? n - 1 - l : (r - l) / 2;
        return {-distance, l, r};
    }

public:
    ExamRoom(int n) : n(n), taken{-1, n} { gaps.insert(gap(-1, n)); }

    int seat() {
        auto [unused, l, r] = *gaps.begin();
        gaps.erase(gaps.begin());
        int p = l == -1 ? 0 : r == n ? n - 1 : l + (r - l) / 2;
        taken.insert(p);
        gaps.insert(gap(l, p));
        gaps.insert(gap(p, r));
        return p;
    }

    void leave(int p) {
        auto it = taken.find(p);
        int l = *prev(it), r = *next(it);
        gaps.erase(gap(l, p));
        gaps.erase(gap(p, r));
        gaps.insert(gap(l, r));
        taken.erase(it);
    }
};

int main() {
    ExamRoom room(10);
    assert(room.seat() == 0);
    assert(room.seat() == 9);
    assert(room.seat() == 4);
    assert(room.seat() == 2);
    room.leave(4);
    assert(room.seat() == 5);
    room.leave(0);
    assert(room.seat() == 0);  // two gaps tie at 2: lowest seat wins

    ExamRoom one(1);
    assert(one.seat() == 0);

    ExamRoom huge(1000000000);
    assert(huge.seat() == 0);
    assert(huge.seat() == 999999999);
    assert(huge.seat() == 499999999);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log s) time per call, where s is the number of students, because each call does a fixed number of set operations. O(s) space.

### P11. Design a Text Editor ([LeetCode 2296](https://leetcode.com/problems/design-a-text-editor/), Hard)

**Problem:** `addText` inserts at a cursor. `deleteText(k)` deletes up to `k` characters to its left and returns how many. `cursorLeft(k)` and `cursorRight(k)` move it inside the text and return the last `min(10, length)` characters to its left.

**Example:** `addText("leetcode")`, then `deleteText(4)` returns 4 and leaves `leet|`, where `|` is the cursor.

**Pattern:** Design: data structure, Stack simulation

**How to recognize it:** All changes happen **at one moving point**.

**Brute force:** One string: each `insert` or `erase` shifts everything on the right, O(n).

**Key idea:** Use two stacks, each with the character nearest to the cursor on top: `before` for the left side and `after` (so stored reversed) for the right side. A move pops from one and pushes to the other.

**Dry run:**

| Call | before | after (top at the right end) | Returns |
|---|---|---|---|
| addText("leetcode") | leetcode | | |
| deleteText(4) | leet | | 4 |
| addText("practice") | leetpractice | | |
| cursorRight(3) | leetpractice | | "etpractice" |
| cursorLeft(8) | leet | ecitcarp | "leet" |
| deleteText(10) | | ecitcarp | 4 |
| cursorRight(6) | practi | ec | "practi" |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class TextEditor {
    string before, after;  // two stacks: back() is the character next to the cursor

    string lastTen() const { return before.substr(before.size() - min<size_t>(10, before.size())); }

public:
    void addText(string text) { before += text; }

    int deleteText(int k) {
        int removed = min(k, (int)before.size());
        before.resize(before.size() - removed);
        return removed;
    }

    string cursorLeft(int k) {
        for (; k > 0 && !before.empty(); k--) {
            after.push_back(before.back());
            before.pop_back();
        }
        return lastTen();
    }

    string cursorRight(int k) {
        for (; k > 0 && !after.empty(); k--) {
            before.push_back(after.back());
            after.pop_back();
        }
        return lastTen();
    }
};

int main() {
    TextEditor editor;
    editor.addText("leetcode");
    assert(editor.deleteText(4) == 4);
    editor.addText("practice");
    assert(editor.cursorRight(3) == "etpractice");
    assert(editor.cursorLeft(8) == "leet");
    assert(editor.deleteText(10) == 4);
    assert(editor.cursorLeft(2) == "");
    assert(editor.cursorRight(6) == "practi");
    editor.addText("X");
    assert(editor.cursorRight(10) == "practiXce");
    cout << "All tests passed\n";
}
```

**Complexity:** `addText` is O(text length) amortized, the others O(k) amortized. O(n) space.

### P12. Design In-Memory File System ([LeetCode 588](https://leetcode.com/problems/design-in-memory-file-system/), Hard, Premium)

**Problem:** Support `ls(path)` (sorted names in a folder, or a file's own name), `mkdir(path)` (with missing parents), `addContentToFile` (create or append) and `readContentFromFile`. All paths are valid.

**Example:** After `mkdir("/a/b/c")` and `addContentToFile("/a/b/c/d", "hello")`, `ls("/")` is `["a"]` and reading the file gives `"hello"`.

**Pattern:** Design: data structure, Trie

**How to recognize it:** Paths share beginnings, and `ls` asks for the **direct children** of one. That is a [trie](../07-trees/13-trie.md) with whole names as edges.

**Key idea:** Each node has a **sorted map** of children, so `ls` needs no extra sorting. One helper walks a path and creates what is missing.

State after each write:

```text
mkdir("/a/b/c")   add("/a/b/c/d", "hello")   add("/a/b/c/d", " world")
/                 /                          /
  a                 a                          a
    b                 b                          b
      c                 c                          c
                          d = "hello"                d = "hello world"
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FileSystem {
    struct Node {
        bool isFile = false;
        string content;
        map<string, unique_ptr<Node>> children;  // sorted by name, freed automatically
    };
    Node root;

    Node* walk(const string& path) {  // creates missing nodes on the way
        Node* node = &root;
        stringstream parts(path);
        string name;
        while (getline(parts, name, '/')) {
            if (name.empty()) continue;  // the text before the first '/'
            unique_ptr<Node>& child = node->children[name];
            if (!child) child = make_unique<Node>();
            node = child.get();
        }
        return node;
    }

public:
    vector<string> ls(string path) {
        Node* node = walk(path);
        if (node->isFile) return {path.substr(path.rfind('/') + 1)};
        vector<string> names;
        for (const auto& entry : node->children) names.push_back(entry.first);
        return names;
    }

    void mkdir(string path) { walk(path); }

    void addContentToFile(string filePath, string content) {
        Node* node = walk(filePath);
        node->isFile = true;
        node->content += content;
    }

    string readContentFromFile(string filePath) { return walk(filePath)->content; }
};

int main() {
    FileSystem fs;
    assert(fs.ls("/").empty());
    fs.mkdir("/a/b/c");
    fs.addContentToFile("/a/b/c/d", "hello");
    assert((fs.ls("/") == vector<string>{"a"}));
    assert(fs.readContentFromFile("/a/b/c/d") == "hello");
    fs.addContentToFile("/a/b/c/d", " world");
    assert(fs.readContentFromFile("/a/b/c/d") == "hello world");

    assert((fs.ls("/a/b/c/d") == vector<string>{"d"}));  // ls on a file
    fs.mkdir("/z");
    fs.addContentToFile("/b", "x");
    assert((fs.ls("/") == vector<string>{"a", "b", "z"}));
    assert(fs.ls("/z").empty());  // empty folder, not a file
    cout << "All tests passed\n";
}
```

**Complexity:** Walking a path of length P through folders with at most c children is O(P log c). `ls`, read and append add the length of the data they copy. Space is O(total length of names and contents).

### P13. Design Search Autocomplete System ([LeetCode 642](https://leetcode.com/problems/design-search-autocomplete-system/), Hard, Premium)

**Problem:** You get past sentences with their counts. `input(c)` takes one character and returns up to 3 most typed sentences that start with the text so far (ties in ASCII order). `#` ends the sentence: count it once more and return nothing.

**Example:** History: "i love you" 5, "island" 3, "iroman" 2, "i love leetcode" 2. Typing `i` gives "i love you", "island", "i love leetcode". The last one beats "iroman" because a space sorts before `r`.

**Pattern:** Design: data structure, Trie

**How to recognize it:** Characters arrive **one at a time**, each extending a **prefix**. Keep your place in a trie.

**Key idea:** Save the top 3 sentence ids in every trie node. When a sentence is recorded, only **its** count rises. So at each node on its path, the new top 3 comes from the old top 3 plus this sentence. Add it, sort the 4 or fewer ids, and keep 3.

**Dry run:** on the history above.

| Typed so far | Saved list in that node | Returned |
|---|---|---|
| `i` | "i love you", "island", "i love leetcode" | the same |
| `i ` (with space) | "i love you", "i love leetcode" | the same |
| `i a` | empty (new node) | nothing |
| `#` | "i a" gets count 1 along its path | nothing |
| `i`, then space | "i love you", "i love leetcode", "i a" | the same |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class AutocompleteSystem {
    struct Node {
        map<char, unique_ptr<Node>> next;
        vector<int> top;  // ids of the best 3 sentences with this prefix
    };
    Node root;
    Node* current = &root;  // node of the typed prefix
    string typed;
    vector<string> text;
    vector<int> count;
    unordered_map<string, int> idOf;

    static Node* step(Node* node, char c) {
        unique_ptr<Node>& child = node->next[c];
        if (!child) child = make_unique<Node>();
        return child.get();
    }

    void record(const string& sentence, int times) {
        auto [it, isNew] = idOf.emplace(sentence, (int)text.size());
        if (isNew) text.push_back(sentence), count.push_back(0);
        int id = it->second;
        count[id] += times;
        auto better = [&](int a, int b) {
            return count[a] != count[b] ? count[a] > count[b] : text[a] < text[b];
        };
        Node* node = &root;
        for (char c : sentence) {
            node = step(node, c);
            vector<int>& top = node->top;
            if (find(top.begin(), top.end(), id) == top.end()) top.push_back(id);
            sort(top.begin(), top.end(), better);
            if (top.size() > 3) top.pop_back();
        }
    }

public:
    AutocompleteSystem(vector<string>& sentences, vector<int>& times) {
        for (int i = 0; i < (int)sentences.size(); i++) record(sentences[i], times[i]);
    }

    vector<string> input(char c) {
        if (c == '#') {
            record(typed, 1);
            typed.clear();
            current = &root;
            return {};
        }
        typed += c;
        current = step(current, c);
        vector<string> result;
        for (int id : current->top) result.push_back(text[id]);
        return result;
    }
};

int main() {
    vector<string> sentences = {"i love you", "island", "iroman", "i love leetcode"};
    vector<int> times = {5, 3, 2, 2};
    AutocompleteSystem system(sentences, times);
    using List = vector<string>;
    assert((system.input('i') == List{"i love you", "island", "i love leetcode"}));
    assert((system.input(' ') == List{"i love you", "i love leetcode"}));
    assert(system.input('a').empty());
    assert(system.input('#').empty());
    system.input('i');
    assert((system.input(' ') == List{"i love you", "i love leetcode", "i a"}));
    for (char c : string("a#i a#i")) system.input(c);  // "i a" now has count 3
    assert((system.input(' ') == List{"i love you", "i a", "i love leetcode"}));
    cout << "All tests passed\n";
}
```

**Complexity:** One typed character is O(log A) for an alphabet of A, plus O(L) to copy 3 sentences of length up to L. For `#`, each of the L nodes sorts at most 4 ids with O(L) comparisons: O(L^2), plus hash work that is O(L) on average. Space is O(total length of all stored and typed sentences).

**Follow-up:** "Counts can also fall." Then each node needs an ordered set of all its sentences.

### P14. Fancy Sequence ([LeetCode 1622](https://leetcode.com/problems/fancy-sequence/), Hard)

**Problem:** Support `append(val)`, `addAll(inc)`, `multAll(m)` and `getIndex(idx)` (the element modulo 10^9 + 7, or -1 if missing). `val`, `inc` and `m` are from 1 to 100, with up to 10^5 calls.

**Example:** `append(2)`, `addAll(3)`, `append(7)`, `multAll(2)` give the sequence `[10, 14]`.

**Pattern:** Design: data structure, Modular arithmetic

**How to recognize it:** Every update touches **all** current elements, and you read one at a time. Updating them one by one is O(n) per call. Instead, remember what happened to the whole list.

**Key idea:** Keep one transform: `real = a * stored + b`. `addAll` adds to `b`. `multAll` multiplies **both** `a` and `b`. A new value must not receive old updates, so store `(val - b) / a`. Under a prime modulus p, divide by `a` by multiplying with its **inverse**: the number that times `a` gives 1 mod p. It equals `a^(p-2)` (see [modular arithmetic](../11-math-geometry-games/03-modular-arithmetic.md)). It exists because `a`, a product of numbers from 1 to 100, is never 0 mod p.

**Dry run:** `500000004` is the inverse of 2.

| Call | a | b | stored | Real values |
|---|---|---|---|---|
| append(2) | 1 | 0 | [2] | 2 |
| addAll(3) | 1 | 3 | [2] | 5 |
| append(7) | 1 | 3 | [2, 4] | 5, 7 |
| multAll(2) | 2 | 6 | [2, 4] | 10, 14 |
| addAll(3) | 2 | 9 | [2, 4] | 13, 17 |
| append(10) | 2 | 9 | [2, 4, 500000004] | 13, 17, 10 |
| multAll(2) | 4 | 18 | [2, 4, 500000004] | 26, 34, 20 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Fancy {
    static constexpr long long MOD = 1000000007;
    vector<long long> stored;
    long long a = 1, b = 0;  // real = a * stored + b (mod MOD)

    static long long power(long long base, long long exponent) {
        long long result = 1;
        for (; exponent > 0; exponent /= 2) {
            if (exponent % 2 == 1) result = result * base % MOD;
            base = base * base % MOD;
        }
        return result;
    }

public:
    void append(int val) {
        long long shifted = (val - b + MOD) % MOD;  // never negative
        stored.push_back(shifted * power(a, MOD - 2) % MOD);
    }
    void addAll(int inc) { b = (b + inc) % MOD; }
    void multAll(int m) {
        a = a * m % MOD;
        b = b * m % MOD;  // earlier additions are multiplied too
    }
    int getIndex(int idx) {
        if (idx >= (int)stored.size()) return -1;
        return (int)((a * stored[idx] + b) % MOD);
    }
};

int main() {
    Fancy fancy;
    assert(fancy.getIndex(0) == -1);
    fancy.append(2), fancy.addAll(3), fancy.append(7), fancy.multAll(2);
    assert(fancy.getIndex(0) == 10);
    fancy.addAll(3), fancy.append(10), fancy.multAll(2);
    assert(fancy.getIndex(0) == 26);
    assert(fancy.getIndex(1) == 34);
    assert(fancy.getIndex(2) == 20);
    assert(fancy.getIndex(3) == -1);

    Fancy big;
    big.append(1);  // 100^5 = 10^10, and 10^10 - 9 * MOD = 999999937
    for (int i = 0; i < 5; i++) big.multAll(100);
    assert(big.getIndex(0) == 999999937);
    cout << "All tests passed\n";
}
```

**Complexity:** `append` is O(log p) amortized for the inverse. The other methods are O(1). Space is O(n) for n elements.

## Common pitfalls

1. **Updating one structure but not the other.** Changing a food's rating and forgetting the ordered set leaves a stale answer. Put both changes in one method.
2. **Erasing with the new key.** `item.rating = newRating; group.erase({-item.rating, food});` removes nothing. Erase first.
3. **Reading with `operator[]`.** `tweets[author].back()` creates an empty list for an unknown author, and `back()` on it is undefined behaviour. Use `find` on reads.
4. **Snake: checking for a collision before the tail leaves.** A legal move into the old tail cell then ends the game. Remove the tail first.
5. **Tic-tac-toe: `else if` between the diagonals.** The centre of an odd board lies on both. Use two `if`s.
6. **Losing part of a refill.** `tokens += (now - last) / 10; last = now;` drops the remainder, so a user who calls every 9 ms never gets a token. Count in units (P4).
7. **Fancy: using `/` under a modulus, or scaling only `a`.** Division needs the modular inverse, and `multAll` must multiply `b` too.

## Practice list

- [ ] [Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter/) (LeetCode 359, Easy, Premium): store the next allowed time per message.
- [ ] [Design Spreadsheet](https://leetcode.com/problems/design-spreadsheet/) (LeetCode 3484, Medium): store the set cells and parse `"=X+Y"`.
- [ ] [Design Hit Counter](https://leetcode.com/problems/design-hit-counter/) (LeetCode 362, Medium, Premium): a queue of `(time, count)` pairs.
- [ ] [Design Excel Sum Formula](https://leetcode.com/problems/design-excel-sum-formula/) (LeetCode 631, Hard, Premium): the dependency graph of Section 4 with ranges.
- [ ] [Design Movie Rental System](https://leetcode.com/problems/design-movie-rental-system/) (LeetCode 1912, Hard): several ordered sets that must stay in step.

## Interview questions

<details>
<summary><strong>Q1. How do you start a design problem?</strong></summary>

I write down every method with its input and output. I ask about limits, ties and which method is called most. Then I pick a structure for the question each method asks, and check every update.

</details>

<details>
<summary><strong>Q2. Ordered set or heap, when values change?</strong></summary>

An ordered set can erase the old value, so it holds one entry per item, with O(log n) updates. A heap cannot erase from the middle, so I push the new value and skip outdated entries at the top. The heap grows with the number of updates.

</details>

<details>
<summary><strong>Q3. Token bucket or sliding window log?</strong></summary>

The log enforces "at most N in any window" exactly, but stores up to N times per user. A token bucket stores little, allows a burst and then holds a steady average rate. I pick the log for a strict rule with a small N, else the bucket.

</details>

<details>
<summary><strong>Q4. How would you make your rate limiter safe for many threads?</strong></summary>

Reading, deciding and writing must happen as one step, or two threads can both take the last token. I put a mutex (a lock) around `allow`. Or I split users into groups, each with its own lock and its own map. With several servers, a shared store must do this update as one step.

</details>
