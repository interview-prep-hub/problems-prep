# Iterators

> **Level:** Intermediate · **Priority:** T1 · **Time:** 210 min · **Read first:** [Stack from zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md), [Tree traversals](../07-trees/02-tree-traversals.md) · **Next:** [Hashing and randomized design](04-hashing-and-randomized-design.md)

An iterator is an object that gives you the items of a collection one at a time. Interviewers like iterator design because it shows whether you can pause a loop, remember your place and continue later.

## Quick revision

- An iterator has `next()` (return one item and move forward) and `hasNext()` (is there another item?). Some also have `peek()` (look without moving).
- The **cursor** is the saved state that says where you are: an index, a pair of indexes, a queue or a stack.
- **Eager** means you build the whole output in the constructor. **Lazy** means each call does only the work that this call needs.
- Calling `hasNext()` once or five times must not change what `next()` returns.
- **Skip helper:** write one function that moves the cursor to the next real item. Call it from `hasNext()`, `next()` and `peek()`.
- Skip empty parts with a `while`, not an `if`. Several empty rows can come in a row.
- **Peeking** over a source that you cannot look into: save one item and a flag that says "saved".
- **2D list:** keep `row` and `col`.
- **Taking turns** between lists (zigzag): a queue of cursors. Pop the front, take one item, push it back if items remain.
- **Nested lists:** a stack of (list, index) pairs. The top is the list you are reading now.
- **BST in sorted order:** a stack that holds a path of left children. Pop a node, then push the left path of its right child.
- **Run-length data:** keep the current run and the count left in it. Never expand the runs.
- A call with a loop inside is often still O(1) **amortized** (on average over a whole sequence of calls), because the cursor only moves forward.
- BST iterator memory is O(h), where h is the height of the tree.
- **Remove** needs the position of the item just returned, besides the cursor. A **checkpoint** is a copy of the whole cursor.

## How to recognize it

Ask these questions. If the first three answers are yes, you need an iterator.

1. Must the caller receive items **one at a time**, through repeated calls?
2. Is the order of the items fixed by a rule (index order, sorted order, taking turns)?
3. Must your object **remember its place** between two calls?
4. Would building the whole output first be too big, too slow or forbidden (for example "use O(h) memory")? A yes means that the iterator must be lazy.

You also need an iterator inside your own algorithm when you must walk **two sequences side by side**, each at its own speed. [P7](#p7-two-sum-iv---input-is-a-bst-leetcode-653-easy) does this with one tree.

| Words in the problem | What they tell you |
|---|---|
| "implement `next()` and `hasNext()`" | Iterator design. First decide what the cursor is |
| "peek", "without moving the pointer" | Save one item ahead, with a flag |
| "flatten a 2D vector", "list of lists" | Two indexes, and a loop that skips empty rows |
| "nested list", "any depth", "list inside a list" | A stack of unfinished lists |
| "alternately", "zigzag", "cyclic order" | A queue of cursors |
| "in-order iterator of a BST", "next smallest" | A stack of nodes on a left path |
| "O(h) memory", "h is the height of the tree" | Do not copy the tree into an array |
| "run-length encoded", "value repeated count times" | Current run plus the count left in it |
| "skip the next n elements" | Subtract whole runs or blocks. Do not step one item at a time |
| "sorted lists, return the next smallest each time" | A heap of cursors |
| "next combination in order" | Keep the current answer and compute the one after it |
| "`remove()` the item that `next()` returned last" | Save that position apart from the cursor, and fix the cursor after deleting |
| "`getState`, `setState`", "resume from a checkpoint" | Return the whole cursor as plain data, and be able to load it back |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "next greater element", "next warmer day" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | The word "next" is about positions in an array. Nobody asks for a `next()` method. |
| You need the whole result once, and you never stop early | [Tree traversals](../07-trees/02-tree-traversals.md) or [recursion](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) | A normal loop or recursion is shorter. There is nothing to pause. |
| "get item number i" of run-length data, for many random i | [Prefix sums](../05-core-patterns/06-prefix-sums.md) and [binary search](../04-sorting-searching/06-binary-search-basics.md) | An iterator only moves forward. Random access needs a table that you can search. |
| "k-th smallest" while values are inserted and deleted | [Order statistics trees](../12-advanced-data-structures/07-order-statistics-and-pbds.md) | Stepping k times costs too much. Subtree sizes jump to the answer. |
| New items keep arriving, and you must return the smallest | [Heaps](../07-trees/11-heap-from-zero.md) | The order is not fixed in advance, so a cursor is not enough. |
| "design a stack or queue with an extra operation" | [Stack and queue design](02-stack-and-queue-design.md) | The caller adds and removes items. It does not walk over a collection. |
| Walk a tree with O(1) extra memory | [Morris traversal](../07-trees/02-tree-traversals.md) | It borrows empty child pointers and changes the tree during the walk. A stack iterator never changes it. |

## 1. The idea in plain English

Think of a bookmark in a book. You read one page, move the bookmark and close the book. Tomorrow the bookmark tells you where to continue. You do not need to copy the unread pages anywhere.

An iterator is a bookmark for a collection. Here it walks over `[4, 7, 9]`. The `^` marks the cursor, which is the next item to be returned.

```text
start                 4  7  9        hasNext() is true
                      ^
next() returns 4      4  7  9        hasNext() is true
                         ^
next() returns 7      4  7  9        hasNext() is true
                            ^
next() returns 9      4  7  9        hasNext() is false
                               ^
```

The three methods have a fixed meaning:

| Method | Returns | Moves forward? |
|---|---|---|
| `hasNext()` | `true` if at least one item is left | No |
| `next()` | The next item | Yes, by one item |
| `peek()` | The next item | No |

The caller normally writes `while (it.hasNext()) use(it.next());`. LeetCode problems usually promise that `next()` is called only when an item is left.

## 2. Eager or lazy

Take the list of lists `[[1, 2], [3, 4], [5, 6]]`. You must return `1, 2, 3, 4, 5, 6`.

- **Eager:** the constructor copies all six numbers into one flat array. `next()` then walks that array.
- **Lazy:** the constructor only sets `row = 0, col = 0`. Each `next()` reads one number and moves the two indexes.

If the caller reads only the first number and stops, the eager version has done six copies for one answer. With a million numbers the difference matters.

| | Eager | Lazy |
|---|---|---|
| Constructor | Does all the work | Does little or none |
| Cost of one call | O(1) every time | Often O(1) amortized. One call can be slower |
| Extra memory | The whole output | Only the cursor |
| Caller stops early | Work is wasted | No wasted work |
| Huge or endless source | Too big, or never finishes | Works |
| Source changes later | Keeps the old copy (a snapshot) | Can break (see [Common pitfalls](#common-pitfalls)) |

In an interview, you can name the eager version first, because it is easy to get right. Then say what it wastes and write the lazy one. Eager is a fair choice when the data is small or when you need a snapshot.

**Amortized** cost means the total cost of a whole sequence of calls, divided by the number of calls. One `next()` may skip many empty rows. But each row is skipped only once in the life of the iterator, so all the skipping together is limited by the number of rows. A full pass over R rows and N numbers therefore costs O(R + N). That is O(1) per call on average, unless empty rows far outnumber the numbers. [Amortized analysis](../00-start-here/07-amortized-analysis.md) explains the idea in detail.

## 3. Choose the cursor

Before you write code, answer one question: **what is the smallest state that tells me which item comes next?**

| Shape of the data | Cursor | Problem |
|---|---|---|
| A source with only `next` and `hasNext`, and you must peek | One saved item and a flag | P1 |
| A list of lists, read row by row | `row`, `col` | P2 |
| Several lists that take turns | A queue of (list, position) | P3 |
| Pairs of (count, value) | Current pair and the count left | P4 |
| A binary search tree in sorted order | A stack of nodes | P5, P7 |
| Lists inside lists, any depth | A stack of (list, position) | P6 |
| Several sorted lists in sorted order | A heap of cursors: see [K-way merge](../05-core-patterns/16-k-way-merge.md) | |
| A list of lists, with `remove()` | `row`, `col` and the position just returned | P8 |
| Several sources in a row, with checkpoints | Source number and that source's own state | P9 |

## 4. Two building blocks

### 4.1 Skip to the next real item

Often the cursor can stand on something that you must not return: an empty row, a finished list or a filtered value. Put all the skipping in **one helper**. After the helper runs, exactly one of two things is true: the cursor stands on a real item, or nothing is left.

Here is an iterator that returns only the even numbers.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class EvenIterator {
    vector<int> data;
    int index = 0;

    // Afterwards index is on an even number, or at the end.
    // A second call right after the first one changes nothing.
    void skipToItem() {
        while (index < (int)data.size() && data[index] % 2 != 0) index++;
    }

public:
    explicit EvenIterator(vector<int> values) : data(move(values)) {}

    bool hasNext() {
        skipToItem();
        return index < (int)data.size();
    }

    int peek() {
        skipToItem();  // the caller may not have called hasNext()
        assert(index < (int)data.size());
        return data[index];
    }

    int next() {
        int value = peek();
        index++;
        return value;
    }
};

int main() {
    EvenIterator it({3, 4, 5, 7, 8});
    assert(it.hasNext());
    assert(it.hasNext());  // asking twice changes nothing
    assert(it.next() == 4);
    assert(it.next() == 8);  // works without hasNext()
    assert(!it.hasNext());

    EvenIterator none({1, 3});
    assert(!none.hasNext());
    EvenIterator empty({});
    assert(!empty.hasNext());
    EvenIterator negative({-3, -2, 0});
    assert(negative.peek() == -2 && negative.next() == -2 && negative.next() == 0);
    cout << "All tests passed\n";
}
```

The trace on `[3, 4, 5, 7, 8]`:

| Call | What the helper does to `index` | Returns | `index` after the call |
|---|---|---|---|
| `hasNext()` | moves 0 to 1 | true | 1 |
| `hasNext()` | nothing | true | 1 |
| `next()` | nothing | 4 | 2 |
| `next()` | moves 2 to 4 | 8 | 5 |
| `hasNext()` | nothing | false | 5 |

`hasNext()` did move `index` in the first row. That is allowed. It only passed over items that the caller will never see.

### 4.2 Save one item ahead

Sometimes you cannot look without taking. A network stream, or another iterator that has only `next()`, gives each item once. To peek, you must take the item and **keep it**.

```text
source:   1  2  3          saved: nothing
peek():   take 1 out  ->   saved: 1        returns 1
peek():   already saved                    returns 1
next():   hand out 1  ->   saved: nothing  returns 1
```

P1 turns this picture into code.

## 5. Nested data: a stack of unfinished places

The list `[[1, 2], [3, [4]], 5]` is really a tree. You must return its leaves from left to right.

```mermaid
flowchart TD
    A["outer list"] --> B["list"]
    A --> C["list"]
    A --> F["5"]
    B --> D["1"]
    B --> E["2"]
    C --> G["3"]
    C --> H["list"]
    H --> I["4"]
```

Recursion can list all the numbers easily: for each item, write it down if it is a number, or recurse if it is a list. The trouble is that a normal C++17 function cannot stop in the middle of recursion, return one number and continue later. So you keep the stack yourself, as data inside the object.

Why a stack? When you go into an inner list, you leave the outer list unfinished. After the inner list ends, you return to the **most recently** left list. Last in, first out.

A BST iterator is the same idea. An **in-order** walk visits the left subtree, then the node, then the right subtree. In a binary search tree this gives sorted order. The stack holds the nodes that you passed on the way down and have not returned yet.

## 6. The C++ style of iterator

The `hasNext` and `next` style is what Java uses, and what these problems ask for. The C++ standard library splits the same jobs differently:

| This chapter | C++ standard library |
|---|---|
| `hasNext()` | `it != container.end()` |
| `peek()` | `*it` |
| move forward | `++it` |
| `next()` | read `*it`, then `++it` |

A C++ iterator does not know where the collection ends. You must keep `end()` too. That is why wrappers often store a pair (current, end).

## 7. Solved problems

### P1. Peeking Iterator ([LeetCode 284](https://leetcode.com/problems/peeking-iterator/), Medium)

**Problem:** You are given an iterator over integers that has only `next()` and `hasNext()`. Build an iterator that also has `peek()`, which returns the next item without moving. All calls to `next()` and `peek()` are valid.

**Example:** over `[1, 2, 3]`, the calls `next()`, `peek()`, `next()`, `next()`, `hasNext()` return `1`, `2`, `2`, `3`, `false`.

**Pattern:** Design: iterator

**How to recognize it:** "Add `peek` to an existing iterator". You may only use its public methods, so you cannot look at its data. Looking costs one `next()` call.

**Brute force:** Drain the whole source into an array in the constructor. Every method becomes easy, but it costs O(n) time and memory before anyone asks for anything. It never finishes on an endless source.

**Key idea:** `peek()` takes one item from the source and saves it. A flag records that an item is saved. `next()` hands out the saved item and clears the flag.

**Dry run:** "Source read" is the number of items already taken from the source.

| Call | Returns | Source read | Flag after | Saved item |
|---|---|---|---|---|
| start | | 0 | false | |
| `next()` | 1 | 1 | false | |
| `peek()` | 2 | 2 | true | 2 |
| `next()` | 2 | 2 | false | |
| `next()` | 3 | 3 | false | |
| `hasNext()` | false | 3 | false | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// A stand-in for the class that LeetCode defines for you. Do not paste it there.
class Iterator {
    vector<int> data;
    int index = 0;

public:
    Iterator(const vector<int>& nums) : data(nums) {}
    int next() { return data[index++]; }
    bool hasNext() const { return index < (int)data.size(); }
};

class PeekingIterator : public Iterator {
    bool hasSaved = false;
    int saved = 0;  // has a meaning only while hasSaved is true

public:
    PeekingIterator(const vector<int>& nums) : Iterator(nums) {}

    int peek() {
        if (!hasSaved) {
            saved = Iterator::next();  // the only way to see it is to take it
            hasSaved = true;
        }
        return saved;
    }

    int next() {
        int value = peek();  // the saved item, or a fresh one
        hasSaved = false;
        return value;
    }

    bool hasNext() const {
        return hasSaved || Iterator::hasNext();  // the saved item still counts
    }
};

int main() {
    PeekingIterator it({1, 2, 3});
    assert(it.next() == 1);
    assert(it.peek() == 2);
    assert(it.next() == 2);
    assert(it.next() == 3);
    assert(!it.hasNext());

    PeekingIterator one({7});
    assert(one.peek() == 7 && one.peek() == 7);
    assert(one.hasNext());  // the source is empty, but 7 is saved
    assert(one.next() == 7);
    assert(!one.hasNext());

    PeekingIterator signs({0, -1, 0});  // values that would be bad "empty" markers
    assert(signs.peek() == 0 && signs.next() == 0);
    assert(signs.peek() == -1 && signs.next() == -1);
    assert(signs.next() == 0 && !signs.hasNext());
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time for each method and O(1) extra memory, because at most one item is saved.

**Edge cases:** `peek()` many times in a row; `hasNext()` after peeking the last item. Do not use `-1` or `0` to mean "nothing saved": in a general iterator these are normal values.

**Follow-up:** "Make it work for any type." Turn the class into a template, and replace the flag and the value with `optional<T>`, which holds either one value or nothing. It also works for types that have no default constructor. This version **wraps** the source instead of inheriting from it.

```cpp compile
template <typename T, typename Source>
class Peeking {
    Source source;
    optional<T> saved;  // empty means that nothing is saved

public:
    explicit Peeking(Source wrapped) : source(move(wrapped)) {}
    const T& peek() {
        if (!saved) saved.emplace(source.next());
        return *saved;
    }
    T next() {
        peek();                   // make sure that an item is saved
        T value = move(*saved);   // move, because some types cannot be copied
        saved.reset();
        return value;
    }
    bool hasNext() const { return saved.has_value() || source.hasNext(); }
};
```

### P2. Flatten 2D Vector ([LeetCode 251](https://leetcode.com/problems/flatten-2d-vector/), Medium, Premium)

**Problem:** Build an iterator over a list of integer lists. It returns all integers row by row, from left to right. Rows may be empty, and there may be no rows at all. All calls to `next()` are valid.

**Example:** `[[1, 2], [], [3]]` gives `1, 2, 3`. The empty middle row gives nothing.

**Pattern:** Design: iterator

**How to recognize it:** "2D vector" plus `next` and `hasNext`. The order is fixed, so the position needs only two numbers.

**Brute force:** Copy all numbers into one array in the constructor. With R rows and N numbers, that is O(R + N) time and O(N) memory, even if the caller reads only one number.

**Key idea:** The cursor is `(row, col)`. While `col` is at the end of its row, go to the start of the next row. This one loop handles the end of a row and any number of empty rows.

**Dry run:** on `[[1, 2], [], [3]]`.

| Call | Rows skipped by the helper | Returns | `(row, col)` after |
|---|---|---|---|
| `next()` | none | 1 | (0, 1) |
| `next()` | none | 2 | (0, 2) |
| `hasNext()` | row 0 (used up), row 1 (empty) | true | (2, 0) |
| `next()` | none | 3 | (2, 1) |
| `hasNext()` | row 2 | false | (3, 0) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Vector2D {
    const vector<vector<int>>& data;  // not copied: the caller keeps it alive and unchanged
    int row = 0;
    int col = 0;

    // A while, not an if: several empty rows may come in a row.
    void skipToItem() {
        while (row < (int)data.size() && col == (int)data[row].size()) {
            row++;
            col = 0;
        }
    }

public:
    Vector2D(vector<vector<int>>& vec) : data(vec) {}

    int next() {
        skipToItem();  // the caller may call next() without hasNext()
        return data[row][col++];
    }

    bool hasNext() {
        skipToItem();
        return row < (int)data.size();
    }
};

int main() {
    vector<vector<int>> example = {{1, 2}, {3}, {4}};
    Vector2D it(example);
    assert(it.next() == 1 && it.next() == 2 && it.next() == 3);
    assert(it.hasNext() && it.hasNext());
    assert(it.next() == 4);
    assert(!it.hasNext());

    vector<vector<int>> middle = {{1, 2}, {}, {3}};  // the example above
    Vector2D m(middle);
    assert(m.next() == 1 && m.next() == 2 && m.hasNext() && m.next() == 3 && !m.hasNext());

    vector<vector<int>> noRows;
    assert(!Vector2D(noRows).hasNext());
    vector<vector<int>> onlyEmpty = {{}, {}};
    assert(!Vector2D(onlyEmpty).hasNext());

    vector<vector<int>> gaps = {{}, {1}, {}, {}, {-500}, {}};
    Vector2D tricky(gaps);
    assert(tricky.next() == 1);  // next() first, with an empty row in front
    assert(tricky.next() == -500);
    assert(!tricky.hasNext());
    cout << "All tests passed\n";
}
```

**Complexity:** The constructor is O(1). A full pass is O(R + N) in total. One call can cost O(R) when many rows are empty, but each row is skipped only once. Extra memory is O(1).

**Edge cases:** no rows; only empty rows; empty rows at the start or the end. If a caller may destroy `vec` early, store a copy instead. That costs O(R + N) once.

**Follow-up:** "Use only C++ iterators." Keep an iterator for the row and one for the position inside it. When no row is left, there is no inner position, so never read it then. This version also needs `vec` to stay alive and unchanged.

```cpp compile
class Vector2D {
    vector<vector<int>>::iterator row, rowEnd;
    vector<int>::iterator item;  // has a meaning only while row != rowEnd

    void skipToItem() {
        while (row != rowEnd && item == row->end()) {
            ++row;
            if (row != rowEnd) item = row->begin();
        }
    }

public:
    Vector2D(vector<vector<int>>& vec) : row(vec.begin()), rowEnd(vec.end()) {
        if (row != rowEnd) item = row->begin();
    }
    int next() {
        skipToItem();
        return *item++;
    }
    bool hasNext() {
        skipToItem();
        return row != rowEnd;
    }
};
```

### P3. Zigzag Iterator ([LeetCode 281](https://leetcode.com/problems/zigzag-iterator/), Medium, Premium)

**Problem:** Given two integer lists, return their items in turns: one from the first, one from the second, and so on. When one list runs out, continue with the other. `next()` is called only while an item is left.

**Example:** `v1 = [1, 2]`, `v2 = [3, 4, 5, 6]` gives `1, 3, 2, 4, 5, 6`.

**Pattern:** Design: iterator

**How to recognize it:** "Alternately", "in turns", "cyclic order". Each list has its own position, and the lists wait in a line for their turn. A line is a [queue](../03-linked-lists-stacks-queues/07-queue-from-zero.md).

**Brute force:** Build the zigzag order into one array in the constructor. O(N) time and memory for N items in total.

**Key idea:** Put one cursor (list, position) per non-empty list into a queue. `next()` takes the front cursor and reads its item. If the list has more items, the cursor goes to the back of the queue. A finished list never comes back, so you never test for it again.

**Dry run:** `v1@0` means "list `v1`, position 0". The front of the queue is on the left.

| Call | Front cursor | Returns | Queue after |
|---|---|---|---|
| start | | | `v1@0, v2@0` |
| `next()` | `v1@0` | 1 | `v2@0, v1@1` |
| `next()` | `v2@0` | 3 | `v1@1, v2@1` |
| `next()` | `v1@1` | 2 | `v2@1` (`v1` is finished) |
| `next()` | `v2@1` | 4 | `v2@2` |
| `next()` | `v2@2` | 5 | `v2@3` |
| `next()` | `v2@3` | 6 | empty |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ZigzagIterator {
    // Each entry is (a list that still has items, the position of its next item).
    queue<pair<const vector<int>*, int>> turns;

    void add(const vector<int>& values) {
        if (!values.empty()) turns.push({&values, 0});  // an empty list gets no turn
    }

public:
    // The lists are not copied. The caller keeps them alive and unchanged.
    ZigzagIterator(vector<int>& v1, vector<int>& v2) {
        add(v1);
        add(v2);
    }

    // Not part of LeetCode 281: the follow-up with k lists.
    explicit ZigzagIterator(vector<vector<int>>& lists) {
        for (const vector<int>& values : lists) add(values);
    }

    int next() {
        auto [values, position] = turns.front();
        turns.pop();
        if (position + 1 < (int)values->size()) turns.push({values, position + 1});  // back of the line
        return (*values)[position];
    }

    bool hasNext() { return !turns.empty(); }
};

vector<int> drain(ZigzagIterator& it) {
    vector<int> result;
    while (it.hasNext()) result.push_back(it.next());
    return result;
}

int main() {
    vector<int> a = {1, 2}, b = {3, 4, 5, 6};
    ZigzagIterator it(a, b);
    assert((drain(it) == vector<int>{1, 3, 2, 4, 5, 6}));

    vector<int> one = {1}, empty;
    ZigzagIterator first(one, empty), second(empty, one);
    assert(drain(first) == vector<int>{1});
    assert(drain(second) == vector<int>{1});

    vector<int> low = {INT_MIN, 0, INT_MAX}, high = {-1};
    ZigzagIterator extreme(low, high);
    assert((drain(extreme) == vector<int>{INT_MIN, -1, 0, INT_MAX}));

    vector<vector<int>> three = {{1, 2, 3}, {4, 5, 6, 7}, {8, 9}};
    ZigzagIterator many(three);
    assert((drain(many) == vector<int>{1, 4, 8, 2, 5, 9, 3, 6, 7}));
    cout << "All tests passed\n";
}
```

**Complexity:** The constructor is O(k) for k lists. `next()` and `hasNext()` are O(1). The queue uses O(k) memory.

**Edge cases:** one list is empty; very different lengths.

**Follow-up:** "What about k lists?" The queue already does it: add every list. The second constructor shows this. Two indexes and a "whose turn" flag also solve k = 2, but they do not grow to k lists cleanly.

### P4. RLE Iterator ([LeetCode 900](https://leetcode.com/problems/rle-iterator/), Medium)

**Problem:** A sequence is stored as run-length pairs: `[count, value, count, value, ...]`. `next(n)` uses up the next `n` items and returns the last one of them. If fewer than `n` items are left, it uses them all up and returns `-1`. The array has at most 1000 numbers. Counts are from 0 to 10^9, values are never negative, and `n` is at least 1.

**Example:** `[3, 8, 0, 9, 2, 5]` means `8, 8, 8, 5, 5`. The calls `next(2)`, `next(1)`, `next(1)`, `next(2)` return `8`, `8`, `5`, `-1`.

**Pattern:** Design: iterator

**How to recognize it:** "Run-length encoded" input, counts as large as 10^9, and a call that jumps over `n` items. You must move over whole runs.

**Brute force:** Expand the runs into an array. With up to 500 runs of 10^9 items each, that is up to 5 * 10^11 items, far too many. Stepping one item at a time without the array costs O(n) per call, which is also too slow.

**Key idea:** Keep the current run and the number of items left in it. If the run has fewer than `n` items, take the whole run: subtract its count from `n` and move on. Otherwise, take `n` items from this run and return its value.

**Dry run:** on `[3, 8, 0, 9, 2, 5]`. "Counts left" lists the three runs, of the values 8, 9 and 5.

| Call | What happens | Returns | `index` after | Counts left |
|---|---|---|---|---|
| start | | | 0 | 3, 0, 2 |
| `next(2)` | run of 8 has 3, take 2 | 8 | 0 | 1, 0, 2 |
| `next(1)` | run of 8 has 1, take 1 | 8 | 0 | 0, 0, 2 |
| `next(1)` | skip the runs with 0 items, take 1 of the 5s | 5 | 4 | 0, 0, 1 |
| `next(2)` | take the last 5, `n` is still 1, no runs left | -1 | 6 | 0, 0, 1 |

The skipped count of the last run is not set to 0. This is safe, because `index` has passed it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RLEIterator {
    vector<int> runs;  // count, value, count, value, ... (a copy, because counts change)
    int index = 0;     // position of the current count

public:
    RLEIterator(vector<int>& encoding) : runs(encoding) {}

    int next(int n) {
        while (index < (int)runs.size() && runs[index] < n) {
            n -= runs[index];  // this whole run is used up, and we still need more
            index += 2;
        }
        if (index == (int)runs.size()) return -1;
        runs[index] -= n;  // the n-th item is inside this run
        return runs[index + 1];
    }
};

int main() {
    vector<int> example = {3, 8, 0, 9, 2, 5};
    RLEIterator it(example);
    assert(it.next(2) == 8);
    assert(it.next(1) == 8);
    assert(it.next(1) == 5);
    assert(it.next(2) == -1);
    assert(it.next(1) == -1);  // it stays finished

    vector<int> zeros = {0, 5, 0, 6};
    assert(RLEIterator(zeros).next(1) == -1);

    vector<int> huge = {1000000000, 1, 1000000000, 2};
    RLEIterator big(huge);
    assert(big.next(1000000000) == 1);  // exactly the whole first run
    assert(big.next(1000000000) == 2);
    assert(big.next(1) == -1);

    // Random test against the expanded array.
    mt19937 random(900);
    for (int test = 0; test < 500; test++) {
        vector<int> encoding, expanded;
        int pairs = 1 + random() % 5;
        for (int p = 0; p < pairs; p++) {
            int count = random() % 4, value = random() % 10;
            encoding.push_back(count);
            encoding.push_back(value);
            expanded.insert(expanded.end(), count, value);
        }
        RLEIterator fast(encoding);
        int used = 0;
        for (int call = 0; call < 8; call++) {
            int n = 1 + random() % 5;
            used = min(used + n, (int)expanded.size() + 1);  // size + 1 means "ran out"
            int expected = used <= (int)expanded.size() ? expanded[used - 1] : -1;
            assert(fast.next(n) == expected);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** All calls together cost O(m + c) for an encoding of length m and c calls, because `index` only moves forward. One call can cost O(m). The copy uses O(m) memory.

**Edge cases:** runs with count 0; `n` exactly equal to the count; calls after the end; the total number of items does not fit in `int`.

**Follow-up:** "What if the caller can also move backward, or ask for item number k?" Build prefix sums of the counts in `long long`. Then [binary search](../04-sorting-searching/06-binary-search-basics.md) for the first prefix sum that is at least k, counting k from 1. Each query costs O(log m).

### P5. Binary Search Tree Iterator ([LeetCode 173](https://leetcode.com/problems/binary-search-tree-iterator/), Medium)

**Problem:** Build an iterator that returns the values of a binary search tree from smallest to largest. All calls to `next()` are valid. The follow-up asks for O(h) memory and average O(1) time per call, where h is the height of the tree.

**Example:** for the tree below, the calls to `next()` return `3, 7, 9, 15, 20`.

```text
      7
     / \
    3   15
       /  \
      9    20
```

**Pattern:** Design: iterator

**How to recognize it:** "Iterator over the in-order traversal" plus "O(h) memory". You may not copy the tree into an array, so you must pause an in-order walk in the middle.

**Brute force:** Run a recursive in-order walk in the constructor and store all n values. `next()` is O(1), but the constructor costs O(n) time and the array costs O(n) memory.

**Key idea:** The smallest value is at the end of the path that always goes left. Push that whole path on a stack, so the top is the smallest node. After you pop a node, the values that come right after it are in its right subtree. So push the left path of its right child. If there is no right child, the new top is already the correct next node: it is the closest ancestor whose left side you have just finished.

**Dry run:** the top of the stack is on the right.

| Call | Popped | Pushed afterwards (left path of the right child) | Returns | Stack after |
|---|---|---|---|---|
| constructor | | 7, 3 (left path of the root) | | `[7, 3]` |
| `next()` | 3 | nothing | 3 | `[7]` |
| `next()` | 7 | 15, 9 | 7 | `[15, 9]` |
| `next()` | 9 | nothing | 9 | `[15]` |
| `next()` | 15 | 20 | 15 | `[20]` |
| `next()` | 20 | nothing | 20 | `[]` |

Now the stack is empty, so `hasNext()` is false.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int value, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(value), left(l), right(r) {}
};

class BSTIterator {
    stack<TreeNode*> path;  // nodes passed on the way down and not yet returned

    void pushLeftPath(TreeNode* node) {
        while (node != nullptr) {
            path.push(node);
            node = node->left;
        }
    }

public:
    BSTIterator(TreeNode* root) { pushLeftPath(root); }

    int next() {
        TreeNode* node = path.top();  // the smallest node not yet returned
        path.pop();
        pushLeftPath(node->right);    // its values come before everything still on the stack
        return node->val;
    }

    bool hasNext() { return !path.empty(); }
};

int main() {
    // The nodes are local variables, so there is nothing to delete.
    TreeNode n9(9), n20(20), n3(3);
    TreeNode n15(15, &n9, &n20);
    TreeNode root(7, &n3, &n15);
    BSTIterator it(&root);
    assert(it.next() == 3);
    assert(it.next() == 7);
    assert(it.hasNext());
    assert(it.next() == 9);
    assert(it.next() == 15);
    assert(it.next() == 20);
    assert(!it.hasNext());

    TreeNode single(0);
    BSTIterator one(&single);
    assert(one.hasNext() && one.next() == 0 && !one.hasNext());

    // A tree that is one long left chain: the height equals the number of nodes.
    vector<TreeNode> chain;
    chain.reserve(100000);  // no reallocation, so the pointers stay valid
    for (int value = 0; value < 100000; value++) {
        chain.emplace_back(value, value == 0 ? nullptr : &chain[value - 1]);
    }
    BSTIterator deep(&chain.back());
    for (int value = 0; value < 100000; value++) assert(deep.next() == value);
    assert(!deep.hasNext());
    cout << "All tests passed\n";
}
```

**Complexity:** The constructor is O(h). Each node is pushed once and popped once during a full walk, so n calls to `next()` cost O(n) in total: O(1) amortized. One call can cost O(h). `hasNext()` is O(1). The stack never holds two nodes from the same level, so it needs O(h) memory.

**Edge cases:** one node; a tree that is a single long chain, where h equals n. `std::stack` keeps its items in dynamically allocated memory, so a deep chain cannot overflow the call stack here.

**Follow-up:** "Return the values from largest to smallest." Mirror the code: push the **right** path, and after a pop, push the right path of the left child. "Also support `prev()`." The simplest way is to keep the returned values in a list with an index into it. `prev()` moves the index back, and `next()` advances the stack only when the index is at the end of the list. The list can grow to O(n).

### P6. Flatten Nested List Iterator ([LeetCode 341](https://leetcode.com/problems/flatten-nested-list-iterator/), Medium)

**Problem:** Each element of a list is either an integer or another list, to any depth. Build an iterator that returns all integers from left to right. LeetCode gives you the `NestedInteger` class with `isInteger()`, `getInteger()` and `getList()`.

**Example:** `[[1, [2]], [], 3]` gives `1, 2, 3`.

**Pattern:** Design: iterator

**How to recognize it:** "Nested list" with unknown depth, read through `next` and `hasNext`. Unknown depth means that two indexes are not enough. You need one saved position for **each** level, in a stack.

**Brute force:** Flatten everything recursively in the constructor. With N integers and L lists, that is O(N + L) time at once, plus O(N) memory for the result and a recursion stack as deep as the nesting.

**Key idea:** The stack holds (list, position) for every list that you are inside. The skip helper looks at the top. If that list is finished, pop it. If its current item is a list, advance the position first, then push the inner list. Stop when the current item is an integer.

**Dry run:** on `[[1, [2]], [], 3]`. Name the lists: A is the outer list, B is `[1, [2]]`, C is `[2]` and E is `[]`. `A:1` means "in list A, the next position is 1". The top is on the right.

| Call | What the helper does | Returns | Stack after |
|---|---|---|---|
| start | | | `A:0` |
| `hasNext()` | A[0] is B: enter it. B[0] is a number: stop | true | `A:1, B:0` |
| `next()` | nothing | 1 | `A:1, B:1` |
| `hasNext()` | B[1] is C: enter it. C[0] is a number | true | `A:1, B:2, C:0` |
| `next()` | nothing | 2 | `A:1, B:2, C:1` |
| `hasNext()` | pop C, pop B. A[1] is E: enter, then pop it. A[2] is a number | true | `A:2` |
| `next()` | nothing | 3 | `A:3` |
| `hasNext()` | pop A | false | empty |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// A stand-in for the class that LeetCode defines for you. Do not paste it there.
class NestedInteger {
    bool single;
    int value = 0;
    vector<NestedInteger> items;

public:
    NestedInteger(int number) : single(true), value(number) {}
    explicit NestedInteger(vector<NestedInteger> list) : single(false), items(move(list)) {}
    bool isInteger() const { return single; }
    int getInteger() const { return value; }
    const vector<NestedInteger>& getList() const { return items; }
};

class NestedIterator {
    // (a list that we are inside, the position of its next item). The back is the innermost list.
    vector<pair<const vector<NestedInteger>*, int>> path;

    // Afterwards the back of path points at an integer, or path is empty.
    void skipToItem() {
        while (!path.empty()) {
            auto [items, position] = path.back();  // copies, safe to use after a push
            if (position == (int)items->size()) {
                path.pop_back();  // this list is finished
                continue;
            }
            const NestedInteger& item = (*items)[position];
            if (item.isInteger()) return;
            path.back().second++;  // BEFORE the push: this inner list is now handled
            path.push_back({&item.getList(), 0});
        }
    }

public:
    // Only pointers are stored, so nestedList must stay alive and unchanged.
    NestedIterator(vector<NestedInteger>& nestedList) { path.push_back({&nestedList, 0}); }

    int next() {
        skipToItem();
        auto& [items, position] = path.back();
        return (*items)[position++].getInteger();
    }

    bool hasNext() {
        skipToItem();
        return !path.empty();
    }
};

NestedInteger group(vector<NestedInteger> items) { return NestedInteger(move(items)); }

// Builds a random list and writes its integers, in order, into flat.
vector<NestedInteger> randomList(mt19937& random, int depth, vector<int>& flat) {
    vector<NestedInteger> result;
    int size = random() % 4;
    for (int i = 0; i < size; i++) {
        if (depth < 4 && random() % 2 == 0) {
            result.push_back(group(randomList(random, depth + 1, flat)));
        } else {
            int number = random() % 100;
            flat.push_back(number);
            result.push_back(number);
        }
    }
    return result;
}

vector<int> drain(vector<NestedInteger>& list) {
    NestedIterator it(list);
    vector<int> result;
    while (it.hasNext()) result.push_back(it.next());
    return result;
}

int main() {
    vector<NestedInteger> example = {group({1, group({2})}), group({}), 3};
    assert((drain(example) == vector<int>{1, 2, 3}));

    vector<NestedInteger> onlyEmpty = {group({group({})}), group({})};
    assert(drain(onlyEmpty).empty());  // the list is not empty, but it has no integers

    vector<NestedInteger> deep = {group({group({group({-7})})}), group({})};
    NestedIterator it(deep);
    assert(it.next() == -7);  // next() without hasNext()
    assert(!it.hasNext());

    mt19937 random(341);
    for (int test = 0; test < 500; test++) {
        vector<int> flat;
        vector<NestedInteger> list = randomList(random, 0, flat);
        NestedIterator fast(list);
        for (int expected : flat) {
            for (int asks = random() % 3; asks > 0; asks--) assert(fast.hasNext());
            assert(fast.next() == expected);
        }
        assert(!fast.hasNext());
    }
    cout << "All tests passed\n";
}
```

**Complexity:** The constructor is O(1). A full walk is O(N + L), because each integer is read once and each list is entered and left once. One call can cost O(L) when many empty lists come in a row. Memory is O(d), where d is the greatest nesting depth.

**Edge cases:** `[[]]` and other inputs with lists but no integers; empty lists between numbers; very deep nesting.

**Follow-up:** "Do it without storing positions." Keep a stack of `NestedInteger` copies, with the next element on top. When the top is a list, pop it and push its elements in **reverse** order. It is shorter, but the stack holds all the waiting items. Copying a list also copies everything inside it, so deep nesting repeats a lot of work. Pushing pointers instead of copies avoids this.

### P7. Two Sum IV - Input is a BST ([LeetCode 653](https://leetcode.com/problems/two-sum-iv-input-is-a-bst/), Easy)

LeetCode rates it Easy, because a hash set solves it. It comes this late because the O(h) memory solution builds on P5 and runs two iterators at once.

**Problem:** Given a binary search tree with at least one node and all values distinct, decide whether two **different** nodes have values that add up to `k`.

**Example:** in the tree below, `k = 11` gives `true`, because `4 + 7 = 11`.

```text
        5
       / \
      3   6
     / \   \
    2   4   7
```

**Pattern:** Design: iterator

**How to recognize it:** "Two values with sum k" in **sorted** data is [two pointers from both ends](../05-core-patterns/01-two-pointers-opposite-ends.md). A BST is sorted data without indexes. One iterator from the small end and one from the large end act as the two pointers.

**Brute force:** Try every pair of nodes: O(n^2). A better first answer walks the tree once and keeps the seen values in a hash set: O(n) time on average and O(n) memory.

**Key idea:** `low` comes from an ascending iterator and `high` from a descending one. If the sum is too small, advance `low`. If it is too large, advance `high`. Stop when they meet.

**Dry run:** `k = 11`. Both stacks have their top on the right. Each row shows the stacks while `low` and `high` are being compared.

| low | high | Sum | Action | Ascending stack | Descending stack |
|---|---|---|---|---|---|
| 2 | 7 | 9 | too small, advance `low` | `[5, 3]` | `[5, 6]` |
| 3 | 7 | 10 | too small, advance `low` | `[5, 4]` | `[5, 6]` |
| 4 | 7 | 11 | found | `[5]` | `[5, 6]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int value, TreeNode* l = nullptr, TreeNode* r = nullptr) : val(value), left(l), right(r) {}
};

class BSTWalker {
    stack<TreeNode*> path;
    bool ascending;

    void pushPath(TreeNode* node) {
        while (node != nullptr) {
            path.push(node);
            node = ascending ? node->left : node->right;
        }
    }

public:
    BSTWalker(TreeNode* root, bool smallestFirst) : ascending(smallestFirst) { pushPath(root); }

    int next() {
        TreeNode* node = path.top();
        path.pop();
        pushPath(ascending ? node->right : node->left);
        return node->val;
    }
};

class Solution {
public:
    bool findTarget(TreeNode* root, int k) {
        BSTWalker fromSmall(root, true), fromLarge(root, false);
        int low = fromSmall.next();
        int high = fromLarge.next();
        // Values are distinct, so low < high means two different nodes.
        // It also means that both walkers still have a value to give.
        while (low < high) {
            if (low + high == k) return true;
            if (low + high < k) low = fromSmall.next();  // low is too small even with the largest partner
            else high = fromLarge.next();                // high is too large even with the smallest partner
        }
        return false;
    }
};

int main() {
    TreeNode n2(2), n4(4), n7(7);
    TreeNode n3(3, &n2, &n4);
    TreeNode n6(6, nullptr, &n7);
    TreeNode root(5, &n3, &n6);
    Solution solution;
    assert(solution.findTarget(&root, 11));
    assert(solution.findTarget(&root, 9));
    assert(!solution.findTarget(&root, 28));
    assert(solution.findTarget(&root, 13));   // 6 + 7, the two largest
    assert(!solution.findTarget(&root, 14));  // 7 may not be used twice
    assert(!solution.findTarget(&root, 4));   // 2 may not be used twice

    TreeNode single(1);
    assert(!solution.findTarget(&single, 2));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each of the two walkers pushes each node at most once. O(h) memory for the two stacks.

**Edge cases:** one node; `k` equal to twice a value; negative values.

**Follow-up:** "What if equal values may appear more than once?" The test `low < high` would stop too early, for example with two nodes of value 5 and `k = 10`. Make the walkers return node pointers, and stop when both return the **same node**.

### P8. Iterator with remove (Classic, Hard)

**Problem:** Add `remove()` to the iterator of [P2](#p2-flatten-2d-vector-leetcode-251-medium-premium). It deletes, from the caller's lists, the item that the latest `next()` returned. If there is no such item (no `next()` yet, or already removed), it throws `logic_error` and changes nothing. An emptied row stays.

**Limits:** 0 to 1000 rows, at most 1000 `int` values in a row and 10^5 in total. `next()` is called only when an item is left. Only `remove()` changes the lists.

**Example:** on `[[1, 2, 3], [], [4]]`, reading 1 and 2 and then calling `remove()` deletes the 2. Reading 3 and calling `remove()` again leaves `[[1], [], [4]]`.

**Pattern:** Design: iterator

**How to recognize it:** "`remove()` the item that `next()` returned last", over a list of lists. The walk is P2: `row`, `col` and the skip loop. The new clue: `remove()` looks **back**, but the cursor looks **forward**, and `hasNext()` may have moved it to another row.

**Brute force:** Store only `passed`, the number of items before the cursor. To find an item by number, walk the R rows and subtract their lengths. `remove()` erases item `passed - 1` (counting from 0) and lowers `passed`. Every `next()` and `remove()` repeats an O(R) walk.

**Key idea:** Keep two positions. The cursor `(row, col)` says where to search next. `(lastRow, lastCol)` says where the returned item is, and a flag says whether you may still remove it. Erasing moves the rest of that row one place to the left:

- If the cursor is still in that row, lower `col` by 1.
- If the cursor is already in a later row, leave it. Its `col` counts inside that other row.

Erasing at `(row, col - 1)` is wrong: after `hasNext()` has moved to a new row, `col` is 0.

**Dry run:** on the example. "Saved" is `(lastRow, lastCol)`, and "used" means that the flag is false.

| Call | Returns | `(row, col)` after | Saved after | Lists after |
|---|---|---|---|---|
| start | | (0, 0) | used | `[[1,2,3], [], [4]]` |
| `next()` | 1 | (0, 1) | (0, 0) | same |
| `next()` | 2 | (0, 2) | (0, 1) | same |
| `remove()` | | (0, 1) | used | `[[1,3], [], [4]]` |
| `next()` | 3 | (0, 2) | (0, 1) | same |
| `hasNext()` | true | (2, 0) | (0, 1) | same |
| `remove()` | | (2, 0) | used | `[[1], [], [4]]` |
| `next()` | 4 | (2, 1) | (2, 0) | same |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RemovingIterator {
    vector<vector<int>>& data;     // the caller's lists: remove() changes them
    int row = 0, col = 0;          // the cursor: where the search for the next item starts
    int lastRow = 0, lastCol = 0;  // where the item returned last is
    bool canRemove = false;        // true after next(), until remove()

    void skipToItem() {
        while (row < (int)data.size() && col == (int)data[row].size()) {
            row++;
            col = 0;
        }
    }

public:
    explicit RemovingIterator(vector<vector<int>>& lists) : data(lists) {}

    bool hasNext() {
        skipToItem();
        return row < (int)data.size();
    }

    int next() {
        skipToItem();
        assert(row < (int)data.size());
        lastRow = row;
        lastCol = col;
        canRemove = true;
        return data[row][col++];
    }

    void remove() {
        if (!canRemove) throw logic_error("remove() needs a new next()");
        data[lastRow].erase(data[lastRow].begin() + lastCol);
        // col must move only if it counts in the row that just became shorter.
        if (row == lastRow) col--;
        canRemove = false;
    }
};

bool removeFails(RemovingIterator& it) {
    try { it.remove(); } catch (const logic_error&) { return true; }
    return false;
}

int main() {
    vector<vector<int>> data = {{1, 2, 3}, {}, {4}};  // the example
    RemovingIterator it(data);
    assert(it.next() == 1 && it.next() == 2);
    it.remove();  // removes the 2
    assert(it.next() == 3);
    assert(it.hasNext());  // the cursor moves to the row of the 4
    it.remove();           // must still remove the 3
    assert(it.next() == 4 && !it.hasNext());
    assert((data == vector<vector<int>>{{1}, {}, {4}}));

    vector<vector<int>> blank = {{}, {}};
    RemovingIterator none(blank);
    assert(!none.hasNext() && removeFails(none));

    vector<vector<int>> same = {{5, 5}, {5}};  // equal values, and every item goes
    RemovingIterator all(same);
    assert(removeFails(all));  // no next() yet
    while (all.hasNext()) {
        all.next();
        all.remove();
        assert(removeFails(all));  // twice after one next()
    }
    assert((same == vector<vector<int>>{{}, {}}));

    cout << "All tests passed\n";
}
```

**Complexity:** The constructor is O(1). `row` never moves back, so all skipping in a full walk costs O(R) for R rows: `next()` and `hasNext()` are O(1) amortized, unless empty rows far outnumber the numbers. `remove()` is O(L) for a row of length L, because the later items shift. Extra memory is O(1).

**Edge cases:** `remove()` before any `next()`, twice in a row, or after `hasNext()` has left the row; equal values (delete by position, not by value).

**Follow-up:** "Also delete a row that `remove()` empties." Erase it from the outer list. If `row > lastRow`, lower `row` by 1. Otherwise `col` is now 0 and `row` already names the following row. This costs up to O(R) more. "Make `remove()` O(1)." Store each row as a `std::list<int>`. Erasing through a list iterator is O(1) and leaves iterators to other items valid.

### P9. Resumable iterator (Classic, Hard)

**Problem:** You get several sources of integers, such as file readers. Each has `hasNext()`, `next()`, `getState()` (a `long long` that names its position) and `setState(state)` (go there). Build one iterator that reads source 0 to its end, then source 1, and so on. Its `getState()` returns a **checkpoint**. `setState(checkpoint)` continues from there, backward or forward, also in a new iterator over new sources with the same data in the same order (a restart).

**Limits:** 0 to 1000 sources (some may be empty), 10^5 numbers in total, 10^5 calls. Each source is at its start when you get it, and nobody else uses it. `next()` is called only when an item is left. Checkpoints come from the same data, where a state number always means the same position.

**Example:** over `[1, 2]`, `[]`, `[3]`, call `next()` (1), `next()` (2), save `s = getState()`, call `next()` (3), then `setState(s)`. Then `next()` returns 3 again.

**Pattern:** Design: iterator

**How to recognize it:** "`getState` and `setState`", "pause and resume", "continue after a crash". Several sources read one after another give a cursor with two levels, like `row` and `col` in [P2](#p2-flatten-2d-vector-leetcode-251-medium-premium), with the same loop that skips empty ones. The difference: the inner position is hidden. You can only ask the source for it and give it back.

**Brute force:** The checkpoint is p, the number of items returned so far. `setState` rewinds all k sources and calls `next()` p times: O(k + p). With p and the number of `setState` calls both in the tens of thousands, that is billions of steps.

**Key idea:** The checkpoint is the cursor as plain data: the number of the current source, and that source's own state.

- Sources **before** the current one are not read again from here, so their positions do not matter.
- Sources **after** it must be read from their start, but after a jump back they may be half read. So record every start state in the constructor (do not assume 0), and rewind a source each time the skip loop **enters** it.

**Dry run:** call the sources A = `[1, 2]`, B = `[]` and C = `[3]`. Here a source's state is the number of items read from it. `current` is 0 for A, 2 for C and 3 past the end.

| Call | Returns | `current` after | Read in A, B, C |
|---|---|---|---|
| start | | 0 | 0, 0, 0 |
| `next()` | 1 | 0 | 1, 0, 0 |
| `next()` | 2 | 0 | 2, 0, 0 |
| `s = getState()` | (0, 2) | 0 | 2, 0, 0 |
| `next()` | 3 | 2 | 2, 0, 1 |
| `hasNext()` | false | 3 | 2, 0, 1 |
| `setState(s)` | | 0 | 2, 0, 1 (C is still used up) |
| `next()` | 3 | 2 | 2, 0, 1 (C rewound, then read) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ResumableSource {
public:
    virtual ~ResumableSource() = default;
    virtual bool hasNext() = 0;
    virtual int next() = 0;
    virtual long long getState() = 0;
    virtual void setState(long long state) = 0;
};

// A stand-in source over a list. Its state is the number of items read.
class ListSource : public ResumableSource {
    vector<int> data;
    int index = 0;

public:
    explicit ListSource(vector<int> values) : data(move(values)) {}
    bool hasNext() override { return index < (int)data.size(); }
    int next() override { return data[index++]; }
    long long getState() override { return index; }
    void setState(long long state) override { index = (int)state; }
};

struct Checkpoint {
    int source;        // the current source, or the number of sources when past the last one
    long long inside;  // the state of that source (0 when past the last one)
};

class ResumableIterator {
    vector<ResumableSource*> sources;  // not owned
    vector<long long> starts;          // the state of each source before anything was read
    int current = 0;

    bool pastEnd() const { return current == (int)sources.size(); }

    void skipToItem() {
        while (!pastEnd() && !sources[current]->hasNext()) {
            current++;
            // A visit before a setState() may have left it half read.
            if (!pastEnd()) sources[current]->setState(starts[current]);
        }
    }

public:
    explicit ResumableIterator(vector<ResumableSource*> inputs) : sources(move(inputs)) {
        for (ResumableSource* source : sources) starts.push_back(source->getState());
    }

    bool hasNext() {
        skipToItem();
        return !pastEnd();
    }

    int next() {
        skipToItem();
        return sources[current]->next();
    }

    Checkpoint getState() const {
        if (pastEnd()) return {current, 0};  // there is no source to ask
        return {current, sources[current]->getState()};
    }

    void setState(Checkpoint saved) {
        current = saved.source;
        if (!pastEnd()) sources[current]->setState(saved.inside);
    }
};

int main() {
    ListSource a({1, 2}), b({}), c({3});  // the example
    ResumableIterator it({&a, &b, &c});
    assert(it.next() == 1 && it.next() == 2);
    Checkpoint saved = it.getState();
    assert(it.next() == 3 && !it.hasNext());
    it.setState(saved);
    assert(it.next() == 3 && !it.hasNext());  // c had to be rewound

    ListSource a2({1, 2}), b2({}), c2({3});  // a restart
    ResumableIterator restarted({&a2, &b2, &c2});
    restarted.setState(saved);
    assert(restarted.next() == 3 && !restarted.hasNext());

    ResumableIterator none({});
    none.setState(none.getState());
    assert(!none.hasNext());

    ListSource x({}), y({7}), z({-8});
    ResumableIterator mixed({&x, &y, &z});
    Checkpoint first = mixed.getState();  // stands on an empty source
    assert(mixed.next() == 7 && mixed.next() == -8 && !mixed.hasNext());
    Checkpoint last = mixed.getState();  // past the last source
    mixed.setState(first);
    assert(mixed.next() == 7);
    mixed.setState(last);  // a jump forward
    assert(!mixed.hasNext());
    cout << "All tests passed\n";
}
```

**Complexity:** For k sources with O(1) methods, the constructor is O(k), and `getState` and `setState` are O(1). A walk with no `setState` enters each source once: O(k + N) for N numbers. One `next()` or `hasNext()` is O(k) in the worst case. Jumps back can make you pay that again and again. Memory is O(k) for the start states, and O(1) per checkpoint.

**Edge cases:** no sources; a checkpoint on an empty source, or past the end (no source to ask).

**Follow-up:** "Let the sources take turns, as in P3." A checkpoint then needs the order of the turns and every unfinished source's state: O(k). "A source cannot go back, like a network stream." Wrap it, and keep the items read since the oldest checkpoint that you still need. This allows jumps back, not a restart.

## Common pitfalls

1. **`hasNext()` consumes an item.** Wrong: `hasNext()` moves forward on every call, so two calls in a row lose an item. Fix: it may only skip things that are never returned, and a second call must do nothing.
2. **`next()` trusts that `hasNext()` ran first.** With an empty first row, `data[row][col]` then reads outside the row. Fix: call the skip helper at the start of `next()` and `peek()` too.
3. **`if` instead of `while` when skipping.** `if (row ends) row++;` handles one empty row, but not two in a row. Fix: loop until you stand on a real item or reach the end.
4. **A special value means "nothing saved".** Wrong: `saved == -1`. The source may contain -1. Fix: use a `bool` flag or `optional<T>`.
5. **A non-empty stack is taken to mean "has next".** For `[[]]`, the stack is not empty but no integer exists. Fix: run the skip helper, then test the stack.
6. **A reference into a vector is used after `push_back`.** Wrong: `auto& top = path.back(); path.push_back(...); top.second++;`. The push may move the elements, so `top` can point to freed memory. Fix: change the top **before** the push.
7. **The source dies or changes during the walk.** An iterator that stores pointers, references or C++ iterators into a vector breaks if the vector is destroyed. Inserting into it can break them too, because it may move the elements. Fix: state the contract ("do not change it"), or copy the data in the constructor.
8. **The BST iterator pushes only the right child.** The next value is the leftmost node of the right subtree. Fix: push the right child **and its whole left path**.

## Practice list

Order from easiest to hardest.

- [ ] [Design an Ordered Stream](https://leetcode.com/problems/design-an-ordered-stream/) (LeetCode 1656, Easy): one cursor that moves forward while the next slot is filled.
- [ ] [Leaf-Similar Trees](https://leetcode.com/problems/leaf-similar-trees/) (LeetCode 872, Easy): two stack iterators that return only leaves, compared step by step.
- [ ] [Design Compressed String Iterator](https://leetcode.com/problems/design-compressed-string-iterator/) (LeetCode 604, Easy, Premium): like P4, but read each count from the string only when you reach it.
- [ ] [All Elements in Two Binary Search Trees](https://leetcode.com/problems/all-elements-in-two-binary-search-trees/) (LeetCode 1305, Medium): two BST iterators with `peek`, always take the smaller one.
- [ ] [Iterator for Combination](https://leetcode.com/problems/iterator-for-combination/) (LeetCode 1286, Medium): keep the chosen indexes, move the rightmost one that can still move, and reset those after it.
- [ ] [Mini Parser](https://leetcode.com/problems/mini-parser/) (LeetCode 385, Medium): build a nested list from text with a stack of unfinished lists.
- [ ] [Two Sum BSTs](https://leetcode.com/problems/two-sum-bsts/) (LeetCode 1214, Medium, Premium): walk one tree upwards and the other downwards.
- [ ] [Binary Search Tree Iterator II](https://leetcode.com/problems/binary-search-tree-iterator-ii/) (LeetCode 1586, Medium, Premium): add `prev()` with a list of values already seen.
- [ ] [Product of Two Run-Length Encoded Arrays](https://leetcode.com/problems/product-of-two-run-length-encoded-arrays/) (LeetCode 1868, Medium, Premium): two run cursors, each step takes the smaller remaining count.

## Interview questions

<details>
<summary><strong>Q1. next() in the BST iterator has a loop. Why do you call it O(1)?</strong></summary>

I mean O(1) amortized. Over a full walk, each node is pushed exactly once and popped exactly once. So n calls do about 2n stack operations in total. One single call can still cost O(h).

</details>

<details>
<summary><strong>Q2. May hasNext() change the object?</strong></summary>

It may change internal state, for example by moving past empty rows. It must not change anything that the caller can observe through the methods. So calling it twice gives the same answer, and `next()` returns the same item as before.

</details>

<details>
<summary><strong>Q3. When would you flatten everything in the constructor?</strong></summary>

When the data is small and the caller will read all of it anyway. Also when I need a snapshot, because the source may change during the walk. I would not do it for huge or endless sources, or when the caller often stops early.

</details>

<details>
<summary><strong>Q4. How would you merge k sorted iterators into one sorted iterator?</strong></summary>

I put the first item of each source that is not empty into a min-heap, together with the number of its source. `next()` pops the smallest item, then pushes the following item from the same source, if there is one. Each call costs O(log k), and the heap holds at most k items. The item waiting in the heap works like a peeked value.

</details>

<details>
<summary><strong>Q5. What happens if the collection changes while you iterate over it?</strong></summary>

It depends on what the iterator stores. Pointers into a vector or a tree can become invalid, which is undefined behavior in C++. I can forbid changes, copy the data first, or keep a change counter in the collection that the iterator checks on every call. A likely follow-up is the cost: the copy is O(n), and the counter check is O(1) but only reports the problem.

</details>
