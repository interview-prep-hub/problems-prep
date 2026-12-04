# Deque: Double-Ended Queue

> **Level:** Beginner · **Priority:** T1 · **Time:** 90 min · **Read first:** [Circular queue and ring buffer](08-circular-queue.md), [Doubly linked list](02-doubly-linked-list.md) · **Next:** [Array-based lists and memory](10-array-based-lists-and-memory.md)

A deque (say "deck") lets you add and remove at both ends in O(1). It can act as a stack, a queue, or both at once, and it is the engine behind sliding window maximum and 0-1 BFS. This chapter builds one in two ways, and shows when a problem needs one.

## Quick revision

- A **deque** is a double-ended queue. It has `pushFront`, `pushBack`, `popFront`, `popBack`, `front` and `back`, all O(1). In a growing array, a push is O(1) **amortized** (averaged over many pushes).
- Use only one end, and a deque is a stack. Add at one end and remove at the other, and it is a queue.
- **Circular array version:** keep `head` and `count`. The last item is at `(head + count - 1) % capacity`.
- Moving `head` back: `head = (head - 1 + capacity) % capacity`. Without the `+ capacity`, the result can be negative.
- **Doubly linked list version:** two sentinels (fake nodes at the ends), and O(1) at both ends, with one allocation per item.
- `std::deque` stores items in fixed-size blocks, with a table of pointers to the blocks. So `d[i]` is O(1), with an extra step compared with `vector`.
- `std::stack` and `std::queue` use `std::deque` underneath by default.
- Inserting in the middle of a deque is O(n), just like a `vector`.
- Never read or pop an empty `std::deque`. Check `empty()` first.
- **Input-restricted:** add at one end, remove at both. **Output-restricted:** add at both ends, remove at one.
- **The deque signal:** a stack or a queue is not enough, because you must add at both ends, or remove at both ends.
- Sliding window maximum needs a deque: old items leave at the front, and useless items leave at the back.
- 0-1 BFS needs a deque: cost-0 moves go to the front, and cost-1 moves go to the back.
- **Two deques** can track the middle of a sequence, if you keep their sizes balanced.

## How to recognize it

For a data structure, recognition means asking which operations must be fast. One "yes" below is enough to think of a deque.

1. Do you need to **add** at both ends, or to **remove** at both ends? (A queue also touches both ends, but it only adds at one and only removes at the other.)
2. Do items leave from the front because they are too old, and also from the back because they became useless?
3. Do some new items go ahead of all waiting items, while other new items join at the end?
4. Do you need to add or remove at the front, the back and the exact middle? (This needs two deques.)

| Words in the problem | What they tell you |
|---|---|
| "front and back", "both ends" | A deque, directly |
| "design a circular deque" | A circular array with a size limit |
| "sliding window maximum or minimum" | A [monotonic queue](../05-core-patterns/13-monotonic-queue.md), built on a deque |
| "edges cost 0 or 1" | [0-1 BFS](../08-graphs/04-bfs-shortest-path-patterns.md) with a deque |
| "front, middle and back" | Two deques, kept balanced |
| "undo the newest action", and "forget the oldest when the history is full" | Remove the newest at the back and the oldest at the front |
| "take k cards from either end", for the best total | Not a deque. Use a [fixed window](../05-core-patterns/04-sliding-window-fixed.md) over the cards that stay |
| "two players take turns taking from either end" | Not a deque. Usually [interval DP](../09-dynamic-programming/09-interval-dp.md) |
| "palindrome", comparing both ends | A deque works, but two indexes are simpler on a string |

**Not this structure if:**

| You see | Use instead | Why |
|---|---|---|
| You add and remove at one end only | [Stack](05-stack-from-zero.md) | `vector` is simpler and faster. |
| Add at one end, remove at the other | [Queue](07-queue-from-zero.md) | `std::queue` says what you mean. |
| Fixed size, in arrival order | [Circular queue](08-circular-queue.md) | A plain ring is smaller and simpler. |
| Heavy use of `[]` or sorting | [Vector](../02-arrays-strings-hashing/01-arrays-from-zero.md) | Its items sit in one block, so it is faster. |
| Many inserts in the middle, next to a node you already hold | [Doubly linked list](02-doubly-linked-list.md) | A deque must shift items. A list only changes a few pointers. |
| Always remove the smallest | [Heap](../07-trees/11-heap-from-zero.md) | A deque keeps order by position, not by value. |

## 1. The idea in plain English

Think of a deck of cards on a table. You can put a card on the top or on the bottom. You can take a card from the top or from the bottom. You do not touch the middle.

```text
pushBack(10)      [10]
pushBack(20)      [10, 20]
pushFront(5)      [5, 10, 20]
popBack() -> 20   [5, 10]
popFront() -> 5   [10]
```

Now compare it with the structures you know.

| Structure | Add | Remove |
|---|---|---|
| Stack | one end | the same end |
| Queue | one end | the other end |
| Deque | both ends | both ends |

## 2. Deque with a circular array

A [circular queue](08-circular-queue.md) already wraps its indexes around a fixed array. A deque is the same ring, with one more move: `head` can step backward too.

Keep `head`, the index of the first item, and `count`. Everything else follows.

| Operation | What changes |
|---|---|
| `pushBack` | Write at `(head + count) % capacity`, then `count++` |
| `pushFront` | `head = (head - 1 + capacity) % capacity`, write there, then `count++` |
| `popFront` | Read at `head`, then `head = (head + 1) % capacity`, `count--` |
| `popBack` | `count--`, then read at `(head + count) % capacity` |

The `+ capacity` matters. In C++, `-1 % 4` is `-1`, which is not a valid index.

Watch `head` wrap backward in an array of 4 slots. The reading order always starts at `head`.

```text
start                       [ _,  _,  _,  _]   head = 0, count = 0
pushBack(10)                [10,  _,  _,  _]   head = 0, count = 1
pushBack(20)                [10, 20,  _,  _]   head = 0, count = 2
pushFront(5), head wraps    [10, 20,  _,  5]   head = 3, count = 3     reads 5, 10, 20
pushFront(1), head steps    [10, 20,  1,  5]   head = 2, count = 4     reads 1, 5, 10, 20
```

When the array is full, this version grows. A plain copy would break the order, because the first item may be in the middle of the array. So the code copies the items in reading order, and resets `head` to 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ArrayDeque {
    vector<int> slots;
    int head = 0;   // the index of the first item
    int count = 0;

    int capacity() const { return (int)slots.size(); }
    int slotOf(int position) const { return (head + position) % capacity(); }

    void growIfFull() {
        if (count < capacity()) return;
        vector<int> bigger(capacity() * 2);
        for (int i = 0; i < count; i++) bigger[i] = slots[slotOf(i)];  // copy in reading order
        slots = move(bigger);
        head = 0;
    }

    void requireNotEmpty() const {
        if (count == 0) throw out_of_range("deque is empty");
    }

public:
    explicit ArrayDeque(int startCapacity = 2) : slots(max(startCapacity, 1)) {}  // doubling 0 gives 0

    bool empty() const { return count == 0; }
    int size() const { return count; }

    int at(int position) const {
        if (position < 0 || position >= count) throw out_of_range("bad position");
        return slots[slotOf(position)];
    }

    int front() const {
        requireNotEmpty();
        return slots[head];
    }

    int back() const {
        requireNotEmpty();
        return slots[slotOf(count - 1)];
    }

    void pushBack(int value) {
        growIfFull();
        slots[slotOf(count)] = value;
        count++;
    }

    void pushFront(int value) {
        growIfFull();
        head = (head - 1 + capacity()) % capacity();
        slots[head] = value;
        count++;
    }

    int popFront() {
        requireNotEmpty();
        int value = slots[head];
        head = (head + 1) % capacity();
        count--;
        return value;
    }

    int popBack() {
        requireNotEmpty();
        count--;
        return slots[slotOf(count)];
    }
};

void show(const string& action, const ArrayDeque& items) {
    cout << left << setw(18) << action << "[";
    for (int i = 0; i < items.size(); i++) cout << (i ? ", " : "") << items.at(i);
    cout << "]\n";
}

int main() {
    ArrayDeque items;
    items.pushBack(10);
    show("pushBack(10)", items);
    items.pushBack(20);
    show("pushBack(20)", items);
    items.pushFront(5);          // the array is full, so it grows here
    show("pushFront(5)", items);
    items.pushFront(1);
    show("pushFront(1)", items);
    assert(items.front() == 1 && items.back() == 20 && items.at(2) == 10);
    assert(items.popBack() == 20);
    show("popBack() -> 20", items);
    assert(items.popFront() == 1);
    show("popFront() -> 1", items);
    assert(items.popFront() == 5 && items.popBack() == 10 && items.empty());
    show("empty again", items);

    bool threw = false;
    try {
        items.popFront();
    } catch (const out_of_range&) {
        threw = true;
    }
    assert(threw);

    ArrayDeque tiny(0);          // a start capacity of 0 must still work
    tiny.pushFront(7);
    tiny.pushBack(8);
    assert(tiny.front() == 7 && tiny.back() == 8);

    // Random steps must match std::deque. The seed is fixed.
    ArrayDeque mine(1);
    deque<int> model;
    mt19937 rng(21);
    for (int step = 0; step < 20000; step++) {
        int choice = (int)(rng() % 4), value = (int)(rng() % 1000);
        if (choice == 0) {
            mine.pushBack(value);
            model.push_back(value);
        } else if (choice == 1) {
            mine.pushFront(value);
            model.push_front(value);
        } else if (choice == 2 && !model.empty()) {
            assert(mine.popFront() == model.front());
            model.pop_front();
        } else if (choice == 3 && !model.empty()) {
            assert(mine.popBack() == model.back());
            model.pop_back();
        }
        assert(mine.size() == (int)model.size());
        if (!model.empty()) assert(mine.front() == model.front() && mine.back() == model.back());
    }
    cout << "All tests passed\n";
}
```

```text output
pushBack(10)      [10]
pushBack(20)      [10, 20]
pushFront(5)      [5, 10, 20]
pushFront(1)      [1, 5, 10, 20]
popBack() -> 20   [1, 5, 10]
popFront() -> 1   [5, 10]
empty again       []
All tests passed
```

**Cost:** the pops, `front`, `back` and `at(i)` are O(1). A push is O(1) amortized. A push that grows the array copies all n items. But the new array is twice as big, so many cheap pushes follow before the next copy. See [Amortized analysis](../00-start-here/07-amortized-analysis.md). This version never shrinks, so its memory stays as large as the largest it ever needed.

## 3. Deque with a doubly linked list

A [doubly linked list](02-doubly-linked-list.md) works well as a deque. You can reach each end in one step, and each node knows both neighbors.

A **sentinel** is a fake node that holds no item. Put one sentinel at each end. Then every real node always has a node before it and a node after it. So the code needs no special case for an empty deque or a single item, and the four changes share two small helpers.

```text
head <-> [1] <-> [2] <-> [3] <-> tail            head and tail are the sentinels

pushFront(0): link a new node between head and the node after head
head <-> [0] <-> [1] <-> [2] <-> [3] <-> tail

popBack(): unlink the node before tail
head <-> [0] <-> [1] <-> [2] <-> tail
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class LinkedDeque {
    struct Node {
        int value;
        Node* prev;
        Node* next;
    };
    Node* head;  // a sentinel before the first item
    Node* tail;  // a sentinel after the last item

    void insertBetween(Node* before, Node* after, int value) {
        Node* node = new Node{value, before, after};
        before->next = node;
        after->prev = node;
    }

    int remove(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
        int value = node->value;
        delete node;
        return value;
    }

    void requireNotEmpty() const {
        if (empty()) throw out_of_range("deque is empty");
    }

public:
    LinkedDeque() : head(new Node{0, nullptr, nullptr}), tail(new Node{0, nullptr, nullptr}) {
        head->next = tail;
        tail->prev = head;
    }

    ~LinkedDeque() {
        while (head != nullptr) {
            Node* following = head->next;
            delete head;
            head = following;
        }
    }

    LinkedDeque(const LinkedDeque&) = delete;
    LinkedDeque& operator=(const LinkedDeque&) = delete;

    bool empty() const { return head->next == tail; }

    void pushFront(int value) { insertBetween(head, head->next, value); }
    void pushBack(int value) { insertBetween(tail->prev, tail, value); }

    int popFront() {
        requireNotEmpty();
        return remove(head->next);
    }

    int popBack() {
        requireNotEmpty();
        return remove(tail->prev);
    }

    int front() const {
        requireNotEmpty();
        return head->next->value;
    }

    int back() const {
        requireNotEmpty();
        return tail->prev->value;
    }
};

int main() {
    LinkedDeque items;
    items.pushBack(2);
    items.pushFront(1);
    items.pushBack(3);
    assert(items.front() == 1 && items.back() == 3);
    assert(items.popFront() == 1 && items.popBack() == 3 && items.popBack() == 2);
    assert(items.empty());

    bool threw = false;
    try {
        items.popBack();
    } catch (const out_of_range&) {
        threw = true;
    }
    assert(threw);

    LinkedDeque mine;
    deque<int> model;
    mt19937 rng(22);
    for (int step = 0; step < 20000; step++) {
        int choice = (int)(rng() % 4), value = (int)(rng() % 1000);
        if (choice == 0) {
            mine.pushBack(value);
            model.push_back(value);
        } else if (choice == 1) {
            mine.pushFront(value);
            model.push_front(value);
        } else if (choice == 2 && !model.empty()) {
            assert(mine.popFront() == model.front());
            model.pop_front();
        } else if (choice == 3 && !model.empty()) {
            assert(mine.popBack() == model.back());
            model.pop_back();
        }
        assert(mine.empty() == model.empty());
        if (!model.empty()) assert(mine.front() == model.front() && mine.back() == model.back());
    }
    cout << "All tests passed\n";
}
```

| Design | Ends | Read position i | Memory | Notes |
|---|---|---|---|---|
| Circular array | O(1) amortized | O(1) | One block, which may have many unused slots | Fast, because the items sit together |
| Doubly linked list | O(1) | O(n) | Two pointers per item | One allocation per item |
| `std::deque` | O(1) amortized | O(1) | Blocks plus a table | The everyday choice |

## 4. `std::deque`

The C++ standard says what `std::deque` can do and how fast. It does not fix how the inside is built. Common libraries use many small blocks of a fixed size, plus a table of pointers to those blocks. So it is not one array, and it is not a linked list.

```text
table:      [ * ]       [ * ]       [ * ]
              |           |           |
              v           v           v
blocks:    [_ _ 1]     [2 3 4]     [5 _ _]
                ^                   ^
              front                back
```

The deque in the picture holds 1, 2, 3, 4, 5. A block here has 3 slots, and the first item is in slot 2 of block 0. (Blocks and slots are counted from 0.) To read `d[3]`, count 2 + 3 = 5 slots from the start of block 0. The block number is 5 / 3 = 1 (whole-number division), and the slot inside it is 5 % 3 = 2. That slot holds 4, the item at position 3. Real libraries use larger blocks.

| Call | What it does | Cost |
|---|---|---|
| `push_front(x)`, `push_back(x)` | Add at an end | O(1) amortized |
| `pop_front()`, `pop_back()` | Remove at an end. They return nothing | O(1) |
| `front()`, `back()` | Read or change an end item | O(1) |
| `d[i]` | Read or change position i | O(1) |
| `size()`, `empty()` | Count the items, or check for none | O(1) |
| `insert`, `erase` in the middle | Shift the items on the shorter side | O(n) |

`front`, `back` and both pops need at least one item. On an empty deque the behavior is undefined: the program may crash, or continue with wrong data. To take a value out, read it with `front()`, then call `pop_front()`.

- Adding at either end fills a free slot in the end block, or adds a new block. Existing items do not move. When the table is full, the library makes a bigger table and copies only the pointers.
- `d[i]` first finds the block, then the slot inside it. It is O(1), but with one more step than `vector`.
- A **reference** is another name for one item. An **iterator** is an object that marks a position and can step to the next one.
- Pushing at either end keeps references to items valid, because the items do not move. It makes all **iterators** invalid, so do not use the old ones again.
- An insert or erase in the middle can move items. It makes references and iterators invalid.
- The items are not in one block. So you cannot pass `&d[0]` to code that expects a plain array.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    deque<int> items = {2, 3};
    items.push_front(1);
    items.push_back(4);
    assert(items[0] == 1 && items[3] == 4 && items.size() == 4);
    assert(items.front() == 1 && items.back() == 4);

    items.pop_front();
    items.pop_back();
    assert(vector<int>(items.begin(), items.end()) == vector<int>({2, 3}));

    int& second = items[1];   // a reference to the value 3
    items.push_front(0);
    items.push_back(9);
    assert(second == 3);      // pushing at the ends does not move existing items

    sort(items.begin(), items.end(), greater<int>());  // it has random access, so sort works
    assert(items.front() == 9);
    cout << "All tests passed\n";
}
```

## 5. Restricted deques

Textbooks name two limited forms.

| Type | Add at | Remove at |
|---|---|---|
| Input-restricted deque | one end only | both ends |
| Output-restricted deque | both ends | one end only |

They need no new code. You use a deque, and call only the allowed operations.

Both forms can still work as a stack and as a queue. Interviewers sometimes ask you to show this.

| Type | As a stack | As a queue |
|---|---|---|
| Input-restricted (here it adds only at the back) | `pushBack`, `popBack` | `pushBack`, `popFront` |
| Output-restricted (here it removes only at the front) | `pushFront`, `popFront` | `pushBack`, `popFront` |

You meet both shapes in real algorithms. A monotonic queue uses a deque in the input-restricted way: new items enter at the back only, and items leave at both ends. 0-1 BFS uses it in the output-restricted way: nodes enter at both ends, and leave at the front only.

## 6. When a problem wants a deque

A deque problem usually has one of these four shapes.

### Both ends matter

Suppose an editor keeps an undo history of at most 3 actions. A new action joins at the back. Undo removes the newest action from the back. When the history is full, the oldest action leaves from the front.

```text
do A                 [A]
do B                 [A, B]
do C                 [A, B, C]
do D (it is full)    [B, C, D]       A leaves at the front
undo                 [B, C]          D leaves at the back
```

A stack cannot drop A. A queue cannot undo D. A deque does both in O(1).

### Sliding window maximum or minimum

You want the largest value in each window of size 3 in `[4, 2, 3, 1]`. A **window** is a block of neighbors that slides one step at a time. Keep a deque of only the values that can still become a maximum.

```text
read 4    [4]
read 2    [4, 2]
read 3    [4, 3]    2 leaves at the back: 3 is newer and bigger    window 4 2 3, max 4
read 1    [3]       4 leaves at the front: it is out of the window
          [3, 1]    1 joins at the back                            window 2 3 1, max 3
```

The values fall from front to back, so the front is the maximum. Each item enters once and leaves at most once, so n items cost O(n) in total. For a minimum, keep the values rising instead. Real code stores indexes, so that it knows when an item is too old. [Monotonic queue](../05-core-patterns/13-monotonic-queue.md) has the code and the proof.

### Edges that cost 0 or 1 (0-1 BFS)

You want the shortest distance from one node to every other node, and each edge costs 0 or 1. Take the edges A to B (cost 1), A to C (cost 0) and C to D (cost 1). Always take the next node from the front. When you find a shorter distance to a neighbor, push the neighbor to the **front** for a cost 0 edge, and to the **back** for a cost 1 edge.

```text
start       [A:0]                node:distance
take A      [B:1]                B costs 1, so it goes to the back
            [C:0, B:1]           C costs 0, so it goes to the front, ahead of B
take C      [B:1, D:1]           D is 0 + 1 = 1, so it goes to the back
take B      [D:1]
take D      []
```

The distances in the deque stay in order, so the front is always a closest waiting node. The total time is O(V + E) for V nodes and E edges. See [BFS shortest path patterns](../08-graphs/04-bfs-shortest-path-patterns.md).

### Work at the middle

Two deques split the sequence into a front half and a back half. Items cross between them to keep the halves balanced. See [P4](#p4-design-front-middle-back-queue-leetcode-1670-medium).

## 7. Solved problems

### P1. Palindrome Check With a Deque (Classic, Easy)

**Problem:** Use a deque to decide whether a string reads the same forwards and backwards.

**Example:** `"level"` gives `true`, because it reads the same from both sides. `"levels"` gives `false`, because the first letter `l` and the last letter `s` differ.

**Pattern:** Deque

**How to recognize it:** A palindrome check compares the two ends, then moves inward. "Look at both ends, then remove both" is exactly what a deque does.

**Key idea:** Load the characters. While at least two remain, pop one from each end and compare them. A single letter left in the middle needs no partner.

**Dry run:** on `"level"`.

| Step | Deque before | Compare | What happens |
|---|---|---|---|
| 1 | `l e v e l` | `l` and `l` | Equal, so both are removed |
| 2 | `e v e` | `e` and `e` | Equal, so both are removed |
| 3 | `v` | nothing | One letter is left, so the answer is `true` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool isPalindrome(const string& text) {
    deque<char> letters(text.begin(), text.end());
    while (letters.size() > 1) {
        char first = letters.front();
        char last = letters.back();
        letters.pop_front();
        letters.pop_back();
        if (first != last) return false;
    }
    return true;
}

int main() {
    assert(isPalindrome("level"));
    assert(isPalindrome("noon"));
    assert(!isPalindrome("levels"));
    assert(isPalindrome("") && isPalindrome("x"));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each letter is removed at most once. O(n) space, because the deque holds a copy of the text.

**Edge cases:** the empty string and a single letter are palindromes. This version treats spaces and capital letters as normal characters.

**Follow-up:** "Can you use less space?" Yes. On a string, two indexes do the same job in O(1) extra space, as in [Strings from zero](../02-arrays-strings-hashing/02-strings-from-zero.md), so prefer them. A deque helps when the text itself changes at both ends between checks, because adding or removing at the front of a `string` is O(n). Then compare `d[i]` with `d[n - 1 - i]`, so that the check does not empty the deque.

### P2. Implement a Stack and a Queue With a Deque (Classic, Easy)

**Problem:** Build a stack and a queue, each on its own deque. Both need `push`, `pop`, `peek` (read the next item without removing it) and `empty`. `pop` and `peek` on an empty structure must throw an error.

**Example:** Push 1, 2, 3 into both. The stack pops 3 first, because 3 is the newest. The queue pops 1 first, because 1 is the oldest.

**Pattern:** Deque

**How to recognize it:** The task is only about order. "Newest out first" means you add and remove at the same end. "Oldest out first" means you add at one end and remove at the other. A deque has both ends open, so it can do either one. In fact, `std::stack` and `std::queue` use `std::deque` underneath by default.

**Key idea:** The stack adds and removes at the back. The queue adds at the back and removes at the front.

**Dry run:** the example.

| Operation | Stack's deque | Stack returns | Queue's deque | Queue returns |
|---|---|---|---|---|
| push 1, 2, 3 | `1 2 3` | | `1 2 3` | |
| pop | `1 2` | 3 | `2 3` | 1 |
| pop | `1` | 2 | `3` | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class DequeStack {
    deque<int> items;

public:
    void push(int value) { items.push_back(value); }
    int peek() const {
        if (items.empty()) throw out_of_range("stack is empty");
        return items.back();
    }
    int pop() {
        int value = peek();  // throws before anything changes
        items.pop_back();
        return value;
    }
    bool empty() const { return items.empty(); }
};

class DequeQueue {
    deque<int> items;

public:
    void push(int value) { items.push_back(value); }
    int peek() const {
        if (items.empty()) throw out_of_range("queue is empty");
        return items.front();
    }
    int pop() {
        int value = peek();
        items.pop_front();
        return value;
    }
    bool empty() const { return items.empty(); }
};

int main() {
    DequeStack stack1;
    DequeQueue queue1;
    for (int value : {1, 2, 3}) {
        stack1.push(value);
        queue1.push(value);
    }
    assert(stack1.peek() == 3 && queue1.peek() == 1);
    assert(stack1.pop() == 3);
    assert(stack1.pop() == 2);
    assert(queue1.pop() == 1);
    assert(queue1.pop() == 2);
    assert(stack1.pop() == 1);
    assert(queue1.pop() == 3);
    assert(stack1.empty() && queue1.empty());

    int errors = 0;
    try {
        stack1.pop();
    } catch (const out_of_range&) {
        errors++;
    }
    try {
        queue1.peek();
    } catch (const out_of_range&) {
        errors++;
    }
    assert(errors == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time per operation (a push is amortized), because each one touches only one end. O(n) space for n stored items.

**Follow-up:** "Can `std::stack` use a `vector` inside?" Yes: write `stack<int, vector<int>>`, because a stack only needs the back. `std::queue` cannot use a `vector`, because it must call `pop_front`, and `vector` has no such method.

### P3. Design Circular Deque ([LeetCode 641](https://leetcode.com/problems/design-circular-deque/), Medium)

**Problem:** Build a deque with a maximum size k. `insertFront`, `insertLast`, `deleteFront` and `deleteLast` return true on success. `getFront` and `getRear` return -1 if the deque is empty. Also build `isEmpty` and `isFull`. Here k is at least 1, and values are from 0 to 1000, so -1 is never a real value.

**Example:** With k = 3: `insertLast(1)`, `insertLast(2)` and `insertFront(3)` succeed. `insertFront(4)` fails, because the deque is full.

**Pattern:** Circular buffer

**How to recognize it:** "Circular" and a fixed size k. No growth is needed, so this is the ring from [section 2](#2-deque-with-a-circular-array), with failure in place of growing.

**Brute force:** Use a `vector`, and `insert` or `erase` at index 0 for the front. Each front change shifts every item, so it costs O(k).

**Key idea:** Keep `head` and `count`. Full is `count == k`, and empty is `count == 0`. Using a count avoids the "`head == tail` can mean empty or full" trap.

**Dry run:** with k = 3. A `_` marks a free slot. The real array may still hold an old value there, but the deque ignores it.

| Operation | Slots | head | count | Returns |
|---|---|---|---|---|
| insertLast(1) | `1 _ _` | 0 | 1 | true |
| insertLast(2) | `1 2 _` | 0 | 2 | true |
| insertFront(3) | `1 2 3` | 2 | 3 | true |
| insertFront(4) | `1 2 3` | 2 | 3 | false |
| getRear() | | | | 2 |
| deleteLast() | `1 _ 3` | 2 | 2 | true |
| insertFront(4) | `1 4 3` | 1 | 3 | true |
| getFront() | | | | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MyCircularDeque {
    vector<int> slots;
    int head = 0;
    int count = 0;

public:
    MyCircularDeque(int k) : slots(k) {}

    bool insertFront(int value) {
        if (isFull()) return false;
        head = (head - 1 + (int)slots.size()) % (int)slots.size();
        slots[head] = value;
        count++;
        return true;
    }

    bool insertLast(int value) {
        if (isFull()) return false;
        slots[(head + count) % slots.size()] = value;
        count++;
        return true;
    }

    bool deleteFront() {
        if (isEmpty()) return false;
        head = (head + 1) % (int)slots.size();
        count--;
        return true;
    }

    bool deleteLast() {
        if (isEmpty()) return false;
        count--;
        return true;
    }

    int getFront() { return isEmpty() ? -1 : slots[head]; }
    int getRear() { return isEmpty() ? -1 : slots[(head + count - 1) % slots.size()]; }
    bool isEmpty() { return count == 0; }
    bool isFull() { return count == (int)slots.size(); }
};

int main() {
    MyCircularDeque items(3);
    assert(items.insertLast(1) && items.insertLast(2) && items.insertFront(3));
    assert(!items.insertFront(4));   // the deque is full
    assert(items.getRear() == 2);
    assert(items.isFull());
    assert(items.deleteLast());
    assert(items.insertFront(4));
    assert(items.getFront() == 4);

    MyCircularDeque single(1);
    assert(single.isEmpty() && single.getFront() == -1 && single.getRear() == -1);
    assert(!single.deleteFront() && !single.deleteLast());  // nothing to delete
    assert(single.insertFront(7) && single.getRear() == 7 && single.isFull());
    assert(single.deleteFront() && single.isEmpty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time per operation, because each one does a fixed amount of index math. Building the deque takes O(k). O(k) space for the k slots.

**Edge cases:** k = 1, where the front and the rear are the same slot. A get or a delete on an empty deque. An insert on a full deque.

**Follow-up:** "Can you do it without `count`?" Yes. Keep `head` and `tail`, where `tail` is the free slot after the last item, and make k + 1 slots. Empty is `head == tail`. Full is `(tail + 1) % (k + 1) == head`. One slot always stays unused, so the two states look different.

### P4. Design Front Middle Back Queue ([LeetCode 1670](https://leetcode.com/problems/design-front-middle-back-queue/), Medium)

**Problem:** Build a queue with `pushFront`, `pushMiddle`, `pushBack`, `popFront`, `popMiddle` and `popBack`. If there are two middle positions, use the one nearer the front. So `popMiddle` on `[1, 2, 3, 4]` removes 2, and `pushMiddle(9)` on `[1, 2, 3]` gives `[1, 9, 2, 3]`. Pops on an empty queue return -1.

**Example:** `pushFront(1)`, `pushBack(2)`, `pushMiddle(3)`, `pushMiddle(4)` gives `[1, 4, 3, 2]`. The first `pushMiddle` gives `[1, 3, 2]`, and the second one puts 4 just before 3.

**Pattern:** Deque, Design: data structure

**How to recognize it:** You need fast work at three places. A `vector` makes the front and the middle O(n). Two deques turn the middle into an end: it is the place where they meet.

**Brute force:** Use a `vector`, and `insert` or `erase` at the right index. Each front or middle operation is O(n). LeetCode allows only 1000 calls, so this passes there, but an interviewer expects O(1).

**Key idea:** Split the items into `left` and `right`, and always keep `right.size()` equal to `left.size()` or one more. Then the middle is always at the join, so every operation is at the end of a deque. After each change, move one item across if the sizes break the rule.

```text
[1, 4, 3, 2]     left: [1, 4]     right: [3, 2]     same size
[4, 3, 2]        left: [4]        right: [3, 2]     right has one more
```

For n items, `left` has n / 2 items, rounded down. Indexes start at 0.

- `pushMiddle` must put the new item at index n / 2, rounded down. That is always the back of `left`.
- `popMiddle` must take index (n - 1) / 2, rounded down. When n is even, that is the last item of `left`. When n is odd, it is the first item of `right`.

**Dry run:** the example, continued.

| Operation | left | right | Returns |
|---|---|---|---|
| pushFront(1) | | 1 | |
| pushBack(2) | 1 | 2 | |
| pushMiddle(3) | 1 | 3, 2 | |
| pushMiddle(4) | 1, 4 | 3, 2 | |
| popFront() | 4 | 3, 2 | 1 |
| popMiddle() | 4 | 2 | 3 |
| popMiddle() | | 2 | 4 |
| popBack() | | | 2 |
| popFront() | | | -1, because the queue is empty |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FrontMiddleBackQueue {
    deque<int> left, right;  // right.size() is left.size() or left.size() + 1

    void rebalance() {
        if (left.size() > right.size()) {
            right.push_front(left.back());
            left.pop_back();
        } else if (right.size() > left.size() + 1) {
            left.push_back(right.front());
            right.pop_front();
        }
    }

public:
    FrontMiddleBackQueue() {}

    void pushFront(int val) {
        left.push_front(val);
        rebalance();
    }

    void pushMiddle(int val) {
        left.push_back(val);
        rebalance();
    }

    void pushBack(int val) {
        right.push_back(val);
        rebalance();
    }

    int popFront() {
        if (right.empty()) return -1;  // by the size rule, right is empty only if both are
        deque<int>& source = left.empty() ? right : left;
        int value = source.front();
        source.pop_front();
        rebalance();
        return value;
    }

    int popMiddle() {
        if (right.empty()) return -1;
        int value;
        if (left.size() == right.size()) {
            value = left.back();
            left.pop_back();
        } else {
            value = right.front();
            right.pop_front();
        }
        rebalance();
        return value;
    }

    int popBack() {
        if (right.empty()) return -1;
        int value = right.back();
        right.pop_back();
        rebalance();
        return value;
    }
};

int main() {
    FrontMiddleBackQueue queue1;
    queue1.pushFront(1);
    queue1.pushBack(2);
    queue1.pushMiddle(3);
    queue1.pushMiddle(4);            // [1, 4, 3, 2]
    assert(queue1.popFront() == 1);
    assert(queue1.popMiddle() == 3);
    assert(queue1.popMiddle() == 4);
    assert(queue1.popBack() == 2);
    assert(queue1.popFront() == -1); // empty

    // Random steps must match a plain vector, which is slow but easy to trust.
    FrontMiddleBackQueue mine;
    vector<int> model;
    mt19937 rng(8);
    for (int step = 0; step < 20000; step++) {
        int choice = (int)(rng() % 6), value = (int)(rng() % 1000), n = (int)model.size();
        if (choice == 0) {
            mine.pushFront(value);
            model.insert(model.begin(), value);
        } else if (choice == 1) {
            mine.pushMiddle(value);
            model.insert(model.begin() + n / 2, value);
        } else if (choice == 2) {
            mine.pushBack(value);
            model.push_back(value);
        } else if (choice == 3) {
            int expected = n ? model.front() : -1;
            assert(mine.popFront() == expected);
            if (n) model.erase(model.begin());
        } else if (choice == 4) {
            int index = (n - 1) / 2;
            int expected = n ? model[index] : -1;
            assert(mine.popMiddle() == expected);
            if (n) model.erase(model.begin() + index);
        } else {
            int expected = n ? model.back() : -1;
            assert(mine.popBack() == expected);
            if (n) model.pop_back();
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) amortized time per operation, because each one changes only the ends of the deques and moves at most one item across. O(n) space for n items.

**Edge cases:** pops on an empty queue. One item, which is the front, the middle and the back at once. `pushMiddle` on an empty queue.

**Follow-up:** "Can you do it with one doubly linked list?" Yes. Keep a pointer to the middle node, and the size. After each change the new middle is the same node, a neighbor of the old one, or the new node. Whether the size is odd or even tells you which. It is also O(1), but the pointer cases are easier to get wrong.

## Common pitfalls

1. **Forgetting `+ capacity` when stepping backward.** `(head - 1) % capacity` can be -1 in C++.
2. **Mixing a negative number with `size()`.** In `(head - 1) % slots.size()` with `head = 0`, C++ first turns -1 into a huge unsigned number, because `size()` is unsigned. With 3 slots the result is 0, but the right slot is 2. With 4 slots the result happens to be right, so a small test can miss the bug. Cast the size to `int`, and add it before `%`.
3. **Copying a full ring with a plain loop from slot 0.** The first item may be in the middle. Copy in reading order, and reset `head`.
4. **Using a deque for heavy indexing.** `vector` is faster, because its items are in one block.
5. **Expecting O(1) inserts in the middle.** `std::deque::insert` must shift items, so it is O(n).
6. **Keeping iterators across pushes.** Pushing at either end of a `std::deque` invalidates its iterators, although references stay valid. Get a new iterator after the push.
7. **Breaking the size rule.** In the two-deque design, every operation that changes a deque must end with a rebalance.
8. **Reading or popping an empty `std::deque`.** `d.front()` and `d.pop_front()` are then undefined behavior. Check `empty()` first. Also, `pop_front` returns nothing, so read the value before you pop.

## Practice list

- [ ] [Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) (LeetCode 622, Medium): the same ring, but you add only at the rear and remove only at the front.
- [ ] [Reveal Cards In Increasing Order](https://leetcode.com/problems/reveal-cards-in-increasing-order/) (LeetCode 950, Medium): sort, then undo the process backwards with a deque.
- [ ] [Maximum Points You Can Obtain from Cards](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/) (LeetCode 1423, Medium): looks like a deque, but a window over the cards that stay is enough.
- [ ] [Jump Game VI](https://leetcode.com/problems/jump-game-vi/) (LeetCode 1696, Medium): a deque keeps the best recent DP value.
- [ ] [Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/) (LeetCode 1438, Medium): one deque for the maximum and one for the minimum.
- [ ] [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) (LeetCode 239, Hard): a deque of indexes, with decreasing values.
- [ ] [Minimum Cost to Make at Least One Valid Path in a Grid](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/) (LeetCode 1368, Hard): 0-1 BFS with a deque.
- [ ] [Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/) (LeetCode 862, Hard): a deque over prefix sums.

## Interview questions

<details>
<summary><strong>Q1. How would you implement a deque, and what are the trade-offs?</strong></summary>

A circular array keeps the items together in memory, so it is fast and gives O(1) access by position, but it must copy everything when it grows. A doubly linked list gives a true O(1) at both ends, but it needs one allocation and two pointers per item, and access by position is O(n). I would use the circular array unless a single slow operation is not acceptable.

</details>

<details>
<summary><strong>Q2. How does `std::deque` give O(1) indexing if its memory is not one block?</strong></summary>

It keeps a table of pointers to fixed-size blocks. To read position i, it works out which block holds i and the offset inside it, which is simple arithmetic plus one pointer lookup. So indexing is O(1), but it does one more step than `vector`, which is why `vector` is faster for heavy indexing.

</details>

<details>
<summary><strong>Q3. Why does sliding window maximum need a deque, not a queue?</strong></summary>

Items must leave from both ends. An old item leaves at the front when it falls out of the window. An item leaves at the back when a newer, larger one arrives, because it can never be the maximum again. A plain queue can only remove at the front.

</details>

<details>
<summary><strong>Q4. Why is 0-1 BFS able to use a deque in place of a heap?</strong></summary>

BFS needs nodes in order of distance. With edge costs of only 0 and 1, the deque holds at most two distinct distances, in order. A cost-0 move gives the same distance as the current node, so it goes to the front, and a cost-1 move goes to the back. The deque stays sorted with O(1) work, so there is no need for the O(log n) cost of a heap.

</details>

<details>
<summary><strong>Q5. How do you get O(1) operations at the middle of a sequence?</strong></summary>

I split it into two deques, and keep their sizes equal or within one. The middle is then always at the place where they meet, so a middle operation becomes an operation at an end. After each change, I move one item across if the size rule is broken.

</details>
