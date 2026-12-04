# Array-Based Lists and Memory

> **Level:** Intermediate · **Priority:** T3 · **Time:** 90 min · **Read first:** [Singly linked list](01-singly-linked-list.md) · **Next:** [Elementary sorts](../04-sorting-searching/01-elementary-sorts.md)

You can build a linked list with no pointers at all, using only arrays and indexes. The same idea manages memory: it hands out free slots and takes them back. This chapter teaches both, then gives short notes on how larger memory managers work.

## Quick revision

- A **cursor-based list** keeps nodes in arrays. A "pointer" is an index, and `-1` means "no node".
- `value[i]` holds the data of slot i. `nextSlot[i]` holds the index of the slot after it.
- A **header node** is an extra first node with no data. With it, every real node has a node before it.
- A **free list** chains all unused slots. Take from its front and return to its front. Both are O(1).
- A **memory pool** gets one big block once, cuts it into equal slots and keeps a free list of them.
- A pool can beat `new` and `delete` in code that runs very often, because it does less work for each object.
- A pool's costs: one object size, a capacity to choose, and bugs such as double free are yours to catch.
- An **abstract data type** says what the operations do, not how the data is stored.
- **Reference counting** frees an object when its count reaches 0. It cannot free a cycle by itself.
- **Mark and sweep** marks everything reachable from the roots, then frees the rest. It handles cycles.
- **First fit** takes the first hole that is big enough, **best fit** the smallest such hole, and **next fit** continues from the last search.
- **External fragmentation:** free memory is in pieces. **Internal fragmentation:** space is wasted inside a block.
- **Boundary tags** let you merge free neighbours in O(1). The **buddy system** uses block sizes that are powers of 2.
- **Compaction** slides used blocks together. Every reference to a moved block must be updated.

## How to recognize it

For a data structure, ask which operations must be fast. Ask these four questions.

1. Do you need cheap insert and delete by relinking, or many same-sized objects that are created and destroyed?
2. Is there a sensible upper limit on how many exist at the same time?
3. Do you have a reason to avoid one heap object per node? For example, the task forbids pointers, or the code must be fast.
4. Can each item live in any slot, so that items do not need to be next to each other?

If all four answers are yes, put the nodes in an array and manage the free slots yourself.

| Words in the problem | What they tell you |
|---|---|
| "without pointers", "without built-in linked list" | Arrays `value` and `nextSlot` |
| "k stacks" or "k queues in one array" | Several chains and one shared free list |
| "at most N objects alive at once", "preallocate" | A fixed-size pool |
| "no memory allocation after startup", "low latency" | A pool, or an arena (section 4) |
| "design a memory allocator", "block of consecutive units" | Search the holes, for example with first fit |
| "find objects that nothing can reach" | Mark and sweep: a graph search from the roots |
| "each element is a value or a nested list" | A generalized list, handled with recursion or a stack |
| "huge matrix with very few non-zero values" | A sparse structure, such as an orthogonal list |
| "copy or save the whole structure" | Indexes stay correct in a copy. Raw pointers do not |

**Not this structure if:**

| You see | Use instead | Why |
|---|---|---|
| The input is already `ListNode* head` | [Singly linked list](01-singly-linked-list.md) | The nodes exist. Relink them. |
| "give out the **smallest** free number or seat" | [Heap](../07-trees/11-heap-from-zero.md) or an ordered set | A free list returns the slot that was freed last, not the smallest one. |
| Jump to position i many times | [Array](../02-arrays-strings-hashing/01-arrays-from-zero.md) | A list must walk to position i, with or without pointers. |
| The oldest item always leaves first, with a fixed size | [Ring buffer](08-circular-queue.md) | Two indexes are enough. No links are needed. |
| Items are added and removed only at the end | [Stack](05-stack-from-zero.md) or `vector` | There are never holes, so there is nothing to track. |
| A block of k **neighbouring** units | A scan of the memory, or a [segment tree](../12-advanced-data-structures/01-segment-tree.md) for large inputs | A free list of single slots does not know which slots are neighbours. |

## 1. The idea in plain English

Think of a row of numbered lockers. Each locker holds one item and a note: "the next item is in locker 3". You can follow the notes from locker to locker. The order of your list is the order of the notes, not the order of the lockers.

```text
slot:       0     1     2     3
value:     30    10     ?    20
nextSlot:  -1     3     ?     0

head = 1:   slot 1 (10)  ->  slot 3 (20)  ->  slot 0 (30)  ->  -1 (end)
```

The list is `10, 20, 30`. Slot 2 is not used.

To insert 15 after the 10, use the empty slot 2. Write 15 in it, set `nextSlot[2] = 3`, then set `nextSlot[1] = 2`. No value moves. This is a linked list in which **an index does the job of a pointer**.

## 2. Abstract data types

An **abstract data type** (ADT) is a promise about behaviour. It lists the values and the operations, and says what each operation does. It does not say how the data is stored.

A **stack** is an ADT: `push` adds an item, and `pop` removes the newest one. You can build it with an array or with a linked list. Code that uses only `push` and `pop` works with both.

| ADT | Main operations | Possible implementations |
|---|---|---|
| List | insert, remove, read at position | Array, pointer-based list, cursor-based list |
| Stack | push, pop, top | Array, linked list |
| Queue | add at back, remove from front | Ring buffer, linked list, two stacks |
| Map | store, find, erase by key | Hash table, balanced search tree |

This idea helps in design questions. First state the operations and how fast each must be. Then choose the storage.

## 3. Cursor-based lists, header nodes and free lists

A **cursor** is an index used as a link. A list built this way is called **cursor-based** or **array-based**.

### Header node

A **header node** is a node at the front that holds no value. Here it is always slot 0. The first real item is `nextSlot[0]`.

Without a header, inserting or removing the first item must change a `head` variable. Every other position changes a `nextSlot` entry. With a header, there is only one case: "change the link of the node before". This is the [dummy node trick](01-singly-linked-list.md), made permanent.

### Free list

When you insert, you need an empty slot. Scanning the array for one costs O(n). Instead, chain the empty slots into a second list, called the **free list**. It uses the same `nextSlot` array, because an empty slot has no other use for it.

```text
slot:       0 (header)   1     2     3     4
value:          -       10    30     ?     ?
nextSlot:       1        2    -1     4    -1

list:        header -> 1 -> 2 -> end
free list:   freeHead = 3 -> 4 -> end
```

- **Take a slot:** `slot = freeHead`, then `freeHead = nextSlot[slot]`.
- **Return a slot:** `nextSlot[slot] = freeHead`, then `freeHead = slot`.

Every slot, except the header, is in exactly one of the two chains. That is the rule to test.

### Why use indexes

| Point | Pointers and `new` | Indexes in arrays |
|---|---|---|
| New node | Asks the general memory manager | Takes a slot from your free list |
| Size of one link | 8 bytes on a typical 64-bit system | 4 bytes for an `int` |
| Nodes in memory | Can be spread out | Close together, inside the arrays |
| Copying the structure | Pointers still point into the old one | Copying the arrays is enough |
| Growing | No limit to set | Fixed capacity, or append to a `vector` |
| Mistakes | Crashes and leaks | A wrong index silently reads another node |

You meet this style outside list problems too. A [trie](../07-trees/13-trie.md) is often a `vector` of nodes whose children are indexes. A [graph](../08-graphs/01-graph-from-zero.md) can store its edge lists in arrays in the same way.

## 4. Memory pools

A **memory pool** asks for one large block of memory once. It cuts the block into **slots** of equal size and keeps the empty slots in a free list. When you need an object, the pool gives you a slot. When you are done, the slot goes back.

Think of a restaurant that owns 20 identical trays. A waiter takes a clean tray from the pile and later puts it back. Nobody buys a new tray for each guest.

### Why a pool can beat `new` and `delete` in hot code

**Hot code** is code that runs a very large number of times. `new` and `delete` use a general memory manager. It must handle any size, often from many threads, so each call has more to do.

| Point | General `new` and `delete` | Fixed-size pool |
|---|---|---|
| Finding space | May search, split or merge blocks | Takes the first free slot |
| Time per call | Can vary. A call may need more memory from the operating system | A few fixed steps, plus your constructor or destructor |
| Bookkeeping | Often some extra bytes for each block | The free list lives inside the empty slots |
| Threads | Must be safe for all threads | A pool used by only one thread needs no lock |
| Objects in memory | Can be spread out | Close together, which helps the CPU cache |

The CPU **cache** is a small, fast memory. It loads neighbouring bytes together, so objects that sit close are faster to visit.

A pool has costs too. It serves one slot size. You must choose a capacity, and the memory stays reserved while the pool lives. Good general allocators are already fast for many programs, so measure before you replace them.

### Arena: the simplest pool

An **arena** keeps one counter, `used`. To allocate, it returns slot `used` and adds 1. It never frees a single item. To free everything, it sets `used` back to 0. This runs no destructors, so keep only plain data in it. Use it when all objects die together, for example all nodes of one test case or one request.

C++17 has ready-made versions in `<memory_resource>`: `std::pmr::unsynchronized_pool_resource` manages pools for several block sizes, and `std::pmr::monotonic_buffer_resource` works like an arena.

## 5. Garbage collection

**Garbage** is memory that the program can no longer reach. A **garbage collector** finds and frees it for you. The **roots** are the places the program can use directly, such as local and global variables.

```text
root --> [0] --> [1] <--> [2]          [3] <--> [4]
         reachable from the root       no path from any root: garbage
```

### Reference counting

Each object stores how many references point to it. A new reference adds 1. A removed reference subtracts 1. At 0, the object is freed, and the counts of the objects it pointed to go down too.

In the picture, objects 3 and 4 point to each other. Each has a count of 1, so neither reaches 0. This is a **cycle**, and plain reference counting leaks it.

### Mark and sweep

1. **Mark:** start at the roots and follow every reference. Mark each object you reach. This is a [graph search](../08-graphs/02-bfs-and-dfs.md).
2. **Sweep:** look at every object. Free the ones without a mark.

Objects 3 and 4 are never marked, so the sweep frees both.

| Point | Reference counting | Mark and sweep |
|---|---|---|
| When memory is freed | As soon as the count reaches 0 | At the next collection |
| Cycles | Leaked, unless something else breaks them | Freed |
| Cost | Work on every reference change | A collection from time to time. A simple collector pauses the program |
| Extra data | A count per object | A mark per object |

C++ has no built-in garbage collector. `std::unique_ptr` gives an object one owner. `std::shared_ptr` uses reference counting, and `std::weak_ptr` looks at an object without being counted, which is how you avoid cycles.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// refs[i] lists the objects that object i points to. Returns the garbage objects.
vector<int> findGarbage(const vector<vector<int>>& refs, const vector<int>& roots) {
    vector<bool> marked(refs.size(), false);
    vector<int> toVisit;
    auto mark = [&](int object) {
        if (!marked[object]) {  // marking once stops us from going around a cycle forever
            marked[object] = true;
            toVisit.push_back(object);
        }
    };
    for (int root : roots) mark(root);
    while (!toVisit.empty()) {  // mark phase: our own stack, so no deep recursion
        int object = toVisit.back();
        toVisit.pop_back();
        for (int child : refs[object]) mark(child);
    }
    vector<int> garbage;        // sweep phase: look at every object
    for (int i = 0; i < (int)refs.size(); i++) {
        if (!marked[i]) garbage.push_back(i);
    }
    return garbage;
}

struct Item {
    shared_ptr<Item> next;  // shared_ptr is reference counting
};

int main() {
    // 0 -> 1 <-> 2, and 3 <-> 4. The only root is object 0.
    vector<vector<int>> refs = {{1}, {2}, {1}, {4}, {3}};
    assert((findGarbage(refs, {0}) == vector<int>{3, 4}));
    assert((findGarbage(refs, {}) == vector<int>{0, 1, 2, 3, 4}));  // no roots: all garbage
    assert((findGarbage(refs, {0, 4}) == vector<int>{}));           // 4 keeps 3 alive
    assert(findGarbage({}, {}).empty());

    auto a = make_shared<Item>();
    auto b = make_shared<Item>();
    a->next = b;
    assert(b.use_count() == 2);  // the variable b and a->next
    b->next = a;                 // now there is a cycle

    weak_ptr<Item> watch = a;    // looks at the object without being counted
    a.reset();
    b.reset();
    assert(!watch.expired());    // leaked: each object still counts the other
    watch.lock()->next.reset();  // break the cycle by hand
    assert(watch.expired());     // now both objects are destroyed
    cout << "All tests passed\n";
}
```

`findGarbage` takes O(n + r + k) time for n objects, r references and k roots, and O(n) extra space.

## 6. Orthogonal and generalized lists

### Orthogonal list

An **orthogonal list** stores a **sparse matrix**, which is a matrix where most values are 0. Only the non-zero values get a node. Each node is in two lists at once: the list of its row and the list of its column.

```text
matrix:   0 5 0 8        rowHead[0] -> (0,1,5) -> (0,3,8)
          0 0 0 0        rowHead[1] -> end
          3 0 0 6        rowHead[2] -> (2,0,3) -> (2,3,6)

                         colHead[0] -> (2,0,3)
                         colHead[1] -> (0,1,5)
                         colHead[2] -> end
                         colHead[3] -> (0,3,8) -> (2,3,6)
```

The node `(0,3,8)` exists only once. Its `right` link leads along row 0, and its `down` link leads along column 3, to `(2,3,6)`.

It applies when the matrix is huge and sparse, values come and go, and you must walk both rows and columns. In an interview, one map per row and one per column is usually easier to write.

### Generalized list

In a **generalized list**, each element is either an **atom** (a single value) or another list. `(a,(b,c),d)` has three elements, and the middle one is a list. Its **depth** is the deepest level of brackets, here 2.

```text
list --> [a] --------> [sublist] --------> [d]
                          |
                          v
                         [b] --> [c]
```

Each node carries a tag that says "atom" or "sublist", and a sublist node points to the first node of its own list. It applies to nested data, such as expressions, folders and nested lists of numbers. You process it with [recursion](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) or a stack. For example, the depth of a list is 1 plus the largest depth among its elements. An atom has depth 0, and an empty list has depth 1.

## 7. Memory allocation strategies

Now the blocks have **different sizes**. A free block is often called a **hole**. When a request arrives, the allocator must choose a hole. The part of the hole that is not needed stays free.

| Strategy | Which hole it takes | Good side | Bad side |
|---|---|---|---|
| First fit | The first that is big enough, from the start | Simple, and can stop early | Small leftovers can pile up near the start |
| Best fit | The smallest that is big enough | Keeps big holes for big requests | A plain list is searched to the end unless a hole fits exactly. Leftovers can be tiny |
| Next fit | The first big enough, from where the last search stopped | Does not rescan the start each time | Tends to cut up big holes everywhere |
| Worst fit | The biggest | Leftovers stay large | Big holes disappear quickly |

Take holes of sizes `10, 4, 20, 7`, in address order. Ask for 6 units, then for 9.

| Strategy | Request 6 | Request 9 | Holes left |
|---|---|---|---|
| First fit | takes from the 10 | takes from the 20 | `4, 4, 11, 7` |
| Best fit | takes from the 7 | takes from the 10 | `1, 4, 20, 1` |
| Next fit, last search stopped at the 20 | takes from the 20 | takes from the same hole, now 14 | `10, 4, 5, 7` |

No strategy is best for every sequence of requests.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// holes[i] is the size of the i-th free block, in address order.
// Each function takes the request from one hole and returns its index, or -1.
int firstFit(vector<int>& holes, int request) {
    for (int i = 0; i < (int)holes.size(); i++) {
        if (holes[i] >= request) {
            holes[i] -= request;
            return i;
        }
    }
    return -1;
}

int bestFit(vector<int>& holes, int request) {
    int best = -1;
    for (int i = 0; i < (int)holes.size(); i++) {
        if (holes[i] >= request && (best == -1 || holes[i] < holes[best])) best = i;
    }
    if (best != -1) holes[best] -= request;
    return best;
}

int nextFit(vector<int>& holes, int request, int& cursor) {  // cursor: where we stopped
    int n = (int)holes.size();
    for (int step = 0; step < n; step++) {
        int i = (cursor + step) % n;  // wrap around to the start
        if (holes[i] >= request) {
            holes[i] -= request;
            cursor = i;
            return i;
        }
    }
    return -1;
}

int main() {
    const vector<int> start = {10, 4, 20, 7};

    vector<int> first = start;
    assert(firstFit(first, 6) == 0 && firstFit(first, 9) == 2);
    assert((first == vector<int>{4, 4, 11, 7}));

    vector<int> best = start;
    assert(bestFit(best, 6) == 3 && bestFit(best, 9) == 0);
    assert((best == vector<int>{1, 4, 20, 1}));
    // 26 units are free, but no single hole can hold 22: external fragmentation.
    assert(accumulate(best.begin(), best.end(), 0) == 26 && bestFit(best, 22) == -1);

    vector<int> next = start;
    int cursor = 2;  // the last search stopped at hole 2
    assert(nextFit(next, 6, cursor) == 2 && nextFit(next, 9, cursor) == 2);
    assert((next == vector<int>{10, 4, 5, 7}));
    assert(nextFit(next, 8, cursor) == 0 && cursor == 0);  // it wrapped around

    vector<int> none;  // no holes at all
    assert(firstFit(none, 1) == -1 && bestFit(none, 1) == -1);
    cout << "All tests passed\n";
}
```

### Fragmentation

- **External fragmentation:** enough memory is free in total, but no single hole is big enough. After best fit above, 26 units are free, yet a request for 22 fails.
- **Internal fragmentation:** a block is bigger than the request, and the spare space inside it is wasted. A 5 byte object in a 16 byte slot wastes 11 bytes.

A fixed-size pool has no external fragmentation for its own object size, because any free slot fits. It can have internal fragmentation.

### Boundary tags

When you free a block, you want to **merge** it with free neighbours, so that holes grow again. With **boundary tags**, each block stores its size and a free or used flag at **both ends**: a header and a footer.

```text
|<------ A ------->|<------ B ------->|<------ C ------->|
[8,free| ... |8,free][12,used| ... |12,used][16,free| ... |16,free]
```

Now free B. The footer just before B's header says that A is free and 8 long. The header just after B's footer says that C is free. Join all three into one hole of 8 + 12 + 16 = 36 and write new tags at its two ends. This is O(1), with no search. The free holes are usually kept in a doubly linked list, so that A and C can be removed from it in O(1).

### Buddy system

All block sizes are powers of 2. A request is rounded up to a power of 2. A larger block is split into two equal halves, called **buddies**, until the size fits. When a block is freed and its buddy is also completely free, the two merge, and the check repeats one level up.

Here the memory has 64 units. Each box shows the start and the size.

```text
start                  [0: 64 free]
ask 10, give 16        [0: 16 USED] [16: 16 free] [32: 32 free]
ask 20, give 32        [0: 16 USED] [16: 16 free] [32: 32 USED]
ask 5,  give 8         [0: 16 USED] [16: 8 USED] [24: 8 free] [32: 32 USED]
free block at 0        [0: 16 free] [16: 8 USED] [24: 8 free] [32: 32 USED]
free block at 16       [0: 32 free] [32: 32 USED]
```

In the last step, 16 merges with 24 into a free block of 16 at address 16. That merges with address 0 into a block of 32. Its buddy at 32 is used, so merging stops.

Finding a buddy is one bit operation: `buddy = start XOR size`, with addresses counted from the start of the memory. For start 16 and size 8, it is 24. See [bit manipulation](../05-core-patterns/17-bit-manipulation.md) for XOR.

The buddy system splits and merges in O(log of the memory size) steps. Its price is internal fragmentation: a request for 33 units takes 64.

## 8. Compaction

**Compaction** slides all used blocks to one end, so that the free memory becomes one big hole.

```text
before:  [A A][. .][B][. . .][C C][.]      6 units free, largest hole is 3
after:   [A A][B][C C][. . . . . .]        6 units free, largest hole is 6
```

It cures external fragmentation, but it costs time to copy the blocks. Also, **every reference to a moved block must be updated**. A garbage collector that knows where all references are can do this. A C++ program with raw pointers cannot be compacted safely from outside. One answer is a **handle**: the program holds an index into a table, and the table holds the address. When a block moves, only the table changes.

## 9. Solved problems

### P1. Cursor-based linked list (Classic, Medium)

**Problem:** Build a list of integers with a fixed capacity, without node pointers. Support insert and remove at the front, the back and any position, plus search and clear.

**Example:** With capacity 4, `pushBack(10)`, `pushBack(30)` and then `insertAt(1, 20)` give the list `10, 20, 30`.

**Pattern:** Data structure implementation

**How to recognize it:** "Implement a linked list with arrays", "no pointers" or "fixed memory". You need relinking, but the nodes must live in storage that you control.

**Brute force:** Keep the items in order in a plain array. Every insert or remove at the front then shifts all n items, which is O(n). A linked layout changes only a few links there.

**Key idea:** Slot 0 is the header. `nextSlot` holds two chains, the list and the free list. Write two helpers: "insert after slot b" and "remove after slot b". The other operations find b and call a helper. Keep `tail`, so that `pushBack` is O(1).

**Dry run:** the state after each operation. `_` means never written. A removed value stays in its slot until the slot is used again.

| Operation | value[1..4] | nextSlot[0..4] | freeHead | tail | List |
|---|---|---|---|---|---|
| start | `_ _ _ _` | -1, 2, 3, 4, -1 | 1 | 0 | empty |
| pushBack(10) | `10 _ _ _` | 1, -1, 3, 4, -1 | 2 | 1 | 10 |
| pushBack(30) | `10 30 _ _` | 1, 2, -1, 4, -1 | 3 | 2 | 10, 30 |
| insertAt(1, 20) | `10 30 20 _` | 1, 3, -1, 2, -1 | 4 | 2 | 10, 20, 30 |
| pushFront(5) | `10 30 20 5` | 4, 3, -1, 2, 1 | -1 | 2 | 5, 10, 20, 30 |
| pushBack(40) gives false | `10 30 20 5` | 4, 3, -1, 2, 1 | -1 | 2 | 5, 10, 20, 30 |
| removeValue(10) | `10 30 20 5` | 4, -1, -1, 2, 3 | 1 | 2 | 5, 20, 30 |
| popBack() gives 30 | `10 30 20 5` | 4, -1, 1, -1, 3 | 2 | 3 | 5, 20 |
| pushBack(40) | `10 40 20 5` | 4, -1, -1, 2, 3 | 1 | 2 | 5, 20, 40 |
| popFront() gives 5 | `10 40 20 5` | 3, -1, -1, 2, 1 | 4 | 2 | 20, 40 |
| removeAt(1) gives 40 | `10 40 20 5` | 3, -1, 4, -1, 1 | 2 | 3 | 20 |
| clear() | `10 40 20 5` | -1, -1, 4, 2, 1 | 3 | 0 | empty |

Follow `removeValue(10)`. The slot before the 10 is slot 4. `nextSlot[4]` becomes 3, which skips slot 1. Then slot 1 goes to the front of the free list. Reading changes nothing: on the list `5, 10, 20, 30`, `at(2)` gives 20 and `indexOf(30)` gives 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class CursorList {
    static constexpr int kNil = -1;  // "no slot". 0 cannot mean this, because slot 0 exists
    static constexpr int kHead = 0;  // the header node: it holds no value

    vector<int> value;
    vector<int> nextSlot;
    int freeHead;       // first free slot
    int tail = kHead;   // last node of the list, or the header when the list is empty
    int count = 0;

    // The slot just before the given position. Position 0 is preceded by the header.
    int slotBefore(int position) const {
        int slot = kHead;
        for (int i = 0; i < position; i++) slot = nextSlot[slot];
        return slot;
    }

    bool insertAfter(int before, int x) {
        if (freeHead == kNil) return false;
        int slot = freeHead;
        freeHead = nextSlot[slot];  // read this before we overwrite nextSlot[slot]
        value[slot] = x;
        nextSlot[slot] = nextSlot[before];
        nextSlot[before] = slot;
        if (before == tail) tail = slot;
        count++;
        return true;
    }

    int removeAfter(int before) {
        int slot = nextSlot[before];
        nextSlot[before] = nextSlot[slot];
        if (slot == tail) tail = before;
        nextSlot[slot] = freeHead;  // the slot goes to the front of the free list
        freeHead = slot;
        count--;
        return value[slot];
    }

public:
    explicit CursorList(int capacity)
        : value(capacity + 1), nextSlot(capacity + 1, kNil), freeHead(capacity > 0 ? 1 : kNil) {
        for (int i = 1; i < capacity; i++) nextSlot[i] = i + 1;
    }

    int size() const { return count; }
    bool empty() const { return count == 0; }
    bool full() const { return freeHead == kNil; }

    // The insert functions return false when no slot or no such position exists.
    bool pushFront(int x) { return insertAfter(kHead, x); }
    bool pushBack(int x) { return insertAfter(tail, x); }
    bool insertAt(int position, int x) {
        if (position < 0 || position > count) return false;
        return insertAfter(slotBefore(position), x);
    }

    // The remove functions return nothing when no such item exists.
    optional<int> removeAt(int position) {
        if (position < 0 || position >= count) return nullopt;
        return removeAfter(slotBefore(position));
    }
    optional<int> popFront() { return removeAt(0); }
    optional<int> popBack() { return removeAt(count - 1); }
    bool removeValue(int x) {  // removes the first copy only
        for (int before = kHead; nextSlot[before] != kNil; before = nextSlot[before]) {
            if (value[nextSlot[before]] == x) {
                removeAfter(before);
                return true;
            }
        }
        return false;
    }

    optional<int> at(int position) const {
        if (position < 0 || position >= count) return nullopt;
        return value[nextSlot[slotBefore(position)]];
    }
    int indexOf(int x) const {  // position of the first copy, or -1
        int position = 0;
        for (int slot = nextSlot[kHead]; slot != kNil; slot = nextSlot[slot], position++) {
            if (value[slot] == x) return position;
        }
        return -1;
    }
    vector<int> toVector() const {
        vector<int> items;
        for (int slot = nextSlot[kHead]; slot != kNil; slot = nextSlot[slot]) items.push_back(value[slot]);
        return items;
    }

    void clear() {  // O(1): the whole chain moves to the free list at once
        if (empty()) return;
        nextSlot[tail] = freeHead;
        freeHead = nextSlot[kHead];
        nextSlot[kHead] = kNil;
        tail = kHead;
        count = 0;
    }

    // For tests: every slot after the header must be in exactly one of the two chains.
    bool isConsistent() const {
        vector<bool> seen(value.size(), false);
        int used = 0, unused = 0, last = kHead;
        for (int slot = nextSlot[kHead]; slot != kNil; slot = nextSlot[slot]) {
            if (slot == kHead || seen[slot]) return false;
            seen[slot] = true;
            last = slot;
            used++;
        }
        for (int slot = freeHead; slot != kNil; slot = nextSlot[slot]) {
            if (slot == kHead || seen[slot]) return false;
            seen[slot] = true;
            unused++;
        }
        return used == count && last == tail && used + unused == (int)value.size() - 1;
    }
};

int main() {
    CursorList list(4);
    assert(list.empty() && !list.popFront() && !list.popBack());
    assert(list.pushBack(10) && list.pushBack(30) && list.insertAt(1, 20) && list.pushFront(5));
    assert(list.full() && !list.pushBack(40));
    assert((list.toVector() == vector<int>{5, 10, 20, 30}));
    assert(list.at(2) == 20 && list.indexOf(30) == 3 && list.indexOf(99) == -1);
    assert(list.removeValue(10) && list.popBack() == 30);
    assert(list.pushBack(40));  // the tail must be right after popBack
    assert((list.toVector() == vector<int>{5, 20, 40}));
    assert(list.popFront() == 5 && list.removeAt(1) == 40);
    list.clear();
    assert(list.empty() && list.isConsistent());

    CursorList none(0);
    assert(none.full() && !none.pushFront(1) && !none.at(0) && none.isConsistent());

    // Random operations must match a plain vector that has the same size limit.
    const int capacity = 8;
    CursorList mine(capacity);
    vector<int> model;
    mt19937 rng(2024);
    for (int step = 0; step < 20000; step++) {
        int operation = (int)(rng() % 10), x = (int)(rng() % 6), n = (int)model.size();
        int position = (int)(rng() % (capacity + 3)) - 1;  // sometimes out of range
        if (operation < 4) {
            if (operation == 0) position = 0;
            if (operation == 1) position = n;
            bool allowed = n < capacity && position >= 0 && position <= n;
            bool done = operation == 0 ? mine.pushFront(x)
                      : operation == 1 ? mine.pushBack(x) : mine.insertAt(position, x);
            assert(done == allowed);
            if (allowed) model.insert(model.begin() + position, x);
        } else if (operation < 7) {
            if (operation == 4) position = 0;
            if (operation == 5) position = n - 1;
            optional<int> got = operation == 4 ? mine.popFront()
                              : operation == 5 ? mine.popBack() : mine.removeAt(position);
            assert(got.has_value() == (position >= 0 && position < n));
            if (got) {
                assert(*got == model[position]);
                model.erase(model.begin() + position);
            }
        } else if (operation == 7) {
            auto it = find(model.begin(), model.end(), x);
            int expected = it == model.end() ? -1 : (int)(it - model.begin());
            assert(mine.indexOf(x) == expected);
            assert(mine.removeValue(x) == (expected != -1));
            if (expected != -1) model.erase(it);
        } else if (operation == 8) {
            optional<int> got = mine.at(position);
            assert(got.has_value() == (position >= 0 && position < n));
            if (got) assert(*got == model[position]);
        } else if (rng() % 8 == 0) {  // rare, so that the list often fills up
            mine.clear();
            model.clear();
        }
        assert(mine.toVector() == model && mine.size() == (int)model.size());
        assert(mine.full() == ((int)model.size() == capacity) && mine.isConsistent());
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `pushFront`, `pushBack`, `popFront` and `clear` are O(1), because they change a fixed number of links. `insertAt`, `removeAt` and `at` are O(position), because they walk there. `popBack`, `indexOf` and `removeValue` are O(n). The constructor takes O(capacity) time, and the two arrays take O(capacity) space.

**Edge cases:** capacity 0; inserting into a full list; removing the last node, which must move `tail` back; a position outside the list.

**Follow-up:** "Can the list grow?" Yes. When the free list is empty, append a new slot to both vectors and use it. Indexes stay correct when a `vector` moves its memory, but pointers into it would not. "Can `popBack` be O(1)?" Add a `prevSlot` array, which makes a [doubly linked list](02-doubly-linked-list.md).

### P2. A fixed-size memory pool with a free list (Classic, Medium)

**Problem:** Build a pool for at most `capacity` objects of type `T`. `create` builds an object in a free slot, or returns `nullptr` when the pool is full. `destroy` ends the object and frees its slot. Neither one asks the heap for a new slot, and objects never move.

**Example:** In a pool of capacity 3, a fourth `create` fails. After `destroy(b)`, the next `create` reuses b's slot.

**Pattern:** Memory allocation

**How to recognize it:** Many objects of **one size**, a known maximum, O(1) to allocate and free, and "do not call `new` in the main loop".

**Brute force:** Keep a `used` flag for each slot and scan for a free one. Each `create` costs O(capacity).

**Key idea:** The bytes of an empty slot are unused, so store the link to the next empty slot inside them. A `union` does this, because its members share the same memory. You need three more C++ tools:

- `alignas(T)` gives the bytes the **alignment** that `T` needs: their address is a multiple of a certain number.
- **Placement new**, written `new (address) T(...)`, builds an object at an address you give. It allocates nothing.
- Because you did not use plain `new`, you call the destructor yourself with `object->~T()`. Never `delete` a pool object.

The `live` flags are for safety only. They reject a double free, and they tell the pool's destructor which objects are still alive.

**Dry run:** the state after each operation, for capacity 3.

```text
operation                 slot 0   slot 1   slot 2    free list    size
start                     free     free     free      0, 1, 2      0
a = create(1)             1        free     free      1, 2         1
b = create(2)             1        2        free      2            2
c = create(3)             1        2        3         empty        3
create(4) gives nullptr   1        2        3         empty        3
destroy(b) gives true     1        free     3         1            2
destroy(b) gives false    1        free     3         1            2
destroy(a) gives true     free     free     3         0, 1         1
d = create(4)             4        free     3         1            2
create(-1) throws         4        free     3         1            2
e = create(5)             4        5        3         empty        3
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

template <typename T>
class MemoryPool {
    // A free slot stores the free list link. A used slot stores a T. Never both.
    union Slot {
        Slot* nextFree;
        alignas(T) unsigned char storage[sizeof(T)];
    };

    vector<Slot> slots;  // sized once, so objects never move
    vector<char> live;   // 1 if the slot holds an object
    Slot* freeHead = nullptr;
    int used = 0;

    // The slot number of an object of this pool, or -1 for any other address.
    int slotOf(const T* object) const {
        uintptr_t address = reinterpret_cast<uintptr_t>(object);
        uintptr_t base = reinterpret_cast<uintptr_t>(slots.data());
        if (address < base || (address - base) % sizeof(Slot) != 0) return -1;
        uintptr_t index = (address - base) / sizeof(Slot);
        return index < slots.size() ? (int)index : -1;
    }

    // launder: the legal C++17 way to reach the T that was built inside these bytes.
    T* objectIn(int index) { return launder(reinterpret_cast<T*>(slots[index].storage)); }

public:
    explicit MemoryPool(int capacity) : slots(capacity), live(capacity, 0) {
        // Link from the back, so that slot 0 is handed out first.
        for (int i = capacity - 1; i >= 0; i--) {
            slots[i].nextFree = freeHead;
            freeHead = &slots[i];
        }
    }

    // A copy would hold links into the original pool.
    MemoryPool(const MemoryPool&) = delete;
    MemoryPool& operator=(const MemoryPool&) = delete;

    ~MemoryPool() {
        for (int i = 0; i < (int)slots.size(); i++) {
            if (!live[i]) continue;
            live[i] = 0;  // first, because ~T() may call destroy on other pool objects
            objectIn(i)->~T();
        }
    }

    // Builds a T in a free slot. Returns nullptr when the pool is full.
    template <typename... Args>
    T* create(Args&&... args) {
        if (freeHead == nullptr) return nullptr;
        Slot* slot = freeHead;
        // Take the slot off the list before building: T's constructor may call create too.
        freeHead = slot->nextFree;  // read it now, because building the T overwrites it
        T* object;
        try {
            // "placement new"; forward passes the arguments on to T's constructor
            object = new (slot->storage) T(forward<Args>(args)...);
        } catch (...) {
            slot->nextFree = freeHead;  // the constructor failed, so put the slot back
            freeHead = slot;
            throw;
        }
        live[slot - slots.data()] = 1;
        used++;
        return object;
    }

    // Returns false for nullptr, for a foreign pointer and for a double free.
    bool destroy(T* object) {
        int index = slotOf(object);
        if (index == -1 || !live[index]) return false;
        live[index] = 0;
        object->~T();  // run the destructor by hand, because we do not call delete
        slots[index].nextFree = freeHead;
        freeHead = &slots[index];
        used--;
        return true;
    }

    int size() const { return used; }
    int capacity() const { return (int)slots.size(); }
    bool full() const { return freeHead == nullptr; }
};

// A test type that counts how many of its objects are alive.
struct Tracked {
    int id;
    int* alive;
    Tracked(int id, int* alive) : id(id), alive(alive) {
        if (id < 0) throw invalid_argument("negative id");
        ++*alive;
    }
    ~Tracked() { --*alive; }
};

int main() {
    int alive = 0;
    {
        MemoryPool<Tracked> pool(3);
        Tracked* a = pool.create(1, &alive);
        Tracked* b = pool.create(2, &alive);
        Tracked* c = pool.create(3, &alive);
        assert(a && b && c && alive == 3 && pool.full());
        assert(pool.create(4, &alive) == nullptr);  // no slot left

        assert(pool.destroy(b) && alive == 2);
        assert(!pool.destroy(b) && alive == 2);     // double free is refused
        assert(pool.destroy(a));
        Tracked* d = pool.create(4, &alive);
        assert(d == a && d->id == 4);               // the last slot freed is reused first
        assert(c->id == 3);                         // other objects did not move

        Tracked outsider(9, &alive);
        assert(!pool.destroy(&outsider) && !pool.destroy(nullptr));
        bool threw = false;
        try {
            pool.create(-1, &alive);
        } catch (const invalid_argument&) {
            threw = true;
        }
        assert(threw && pool.size() == 2);
        assert(pool.create(5, &alive) == b);        // the slot survived the failed constructor
    }
    assert(alive == 0);  // the pool destroyed the objects that were still alive

    // A constructor and a destructor that use the same pool.
    struct Node {
        MemoryPool<Node>& pool;
        Node* child;
        Node(MemoryPool<Node>& pool, int more)
            : pool(pool), child(more > 0 ? pool.create(pool, more - 1) : nullptr) {}
        ~Node() { pool.destroy(child); }
    };
    MemoryPool<Node> chain(3);
    Node* parent = chain.create(chain, 1);
    assert(parent != parent->child && chain.size() == 2);
    assert(chain.destroy(parent) && chain.size() == 0);

    MemoryPool<char> empty(0);
    assert(empty.create('x') == nullptr && empty.full());
    cout << "All tests passed\n";
}
```

**Complexity:** `create` and `destroy` are O(1), plus the time of `T`'s constructor or destructor. Building and destroying the pool is O(capacity). Space is O(capacity): each slot is big enough for a `T` or a pointer, whichever is larger, and each has a one-byte flag.

**Edge cases:** a full pool; capacity 0; a double free; a pointer from somewhere else; a constructor that throws; a constructor or destructor that uses the same pool; objects still alive when the pool dies.

**Follow-up:** "What if someone keeps an old pointer after its slot is reused?" Then `destroy` ends the **new** object, and the flag cannot tell. Keep a generation number for each slot and raise it on every free. Give out the pair (index, generation) and accept it only if the numbers match. "How can the pool grow?" Add a new chunk of slots and link them into the free list. Never move the old chunk. "Many threads?" Give each thread its own pool and destroy each object in the thread that created it, or protect one pool with a lock.

## Common pitfalls

1. **Using 0 to mean "no node".** Slot 0 is a real slot. Use a named constant such as `kNil = -1`.
2. **Overwriting a link before reading it.** Run `freeHead = nextSlot[slot]` before you give `nextSlot[slot]` its new value.
3. **Not returning removed slots.** The list works for a while, then reports "full" while it holds few items.
4. **Freeing a slot twice.** If slot 2 is first in the free list and you free it again, `nextSlot[2]` becomes 2. The next two inserts can then both get slot 2, and the chains break.
5. **Keeping a reference into a growing `vector`.** In `Node& node = nodes[i]; nodes.push_back(x); node.next = 5;` the reference may point to old memory. Store the index and write `nodes[i].next`.
6. **Letting pool objects move.** If you hand out pointers, never reallocate the storage behind them.
7. **Mixing up pool and heap.** Do not `delete` a pool object, and do not skip its destructor.
8. **Expecting `shared_ptr` to free a cycle.** Make one direction a `weak_ptr`.

## Practice list

- [ ] [Design HashSet](https://leetcode.com/problems/design-hashset/) (LeetCode 705, Easy): build the chains with a `nextSlot` array and a free list.
- [ ] [Design HashMap](https://leetcode.com/problems/design-hashmap/) (LeetCode 706, Easy): the same, with a key and a value in each slot.
- [ ] [Design Linked List](https://leetcode.com/problems/design-linked-list/) (LeetCode 707, Medium): solve it with arrays and a header slot.
- [ ] [Design Memory Allocator](https://leetcode.com/problems/design-memory-allocator/) (LeetCode 2502, Medium): first fit by scanning for a long enough free run.
- [ ] [Seat Reservation Manager](https://leetcode.com/problems/seat-reservation-manager/) (LeetCode 1845, Medium): the smallest free seat needs a heap, not a free list.
- [ ] [Flatten Nested List Iterator](https://leetcode.com/problems/flatten-nested-list-iterator/) (LeetCode 341, Medium): a generalized list, walked with a stack.
- [ ] [LRU Cache](https://leetcode.com/problems/lru-cache/) (LeetCode 146, Medium): a doubly linked list in arrays, where the evicted slot is reused.
- [ ] [Design Skiplist](https://leetcode.com/problems/design-skiplist/) (LeetCode 1206, Hard): keep the nodes in a vector and link them by index.

## Interview questions

<details>
<summary><strong>Q1. Why can a memory pool be faster than new and delete?</strong></summary>

A general allocator must handle any size and often many threads. A pool handles one size, so allocating is just removing the first slot from a free list. Its objects also sit close together, which helps the cache. I would still measure first, and I would accept the fixed size and capacity only if the gain is real.

</details>

<details>
<summary><strong>Q2. When would you use indexes instead of pointers?</strong></summary>

When all nodes can live in one array. Indexes can be smaller than pointers, and they stay valid when the array is copied, saved or moved to bigger memory. The price is that the type system does not stop me from using an index with the wrong array.

</details>

<details>
<summary><strong>Q3. Compare reference counting with mark and sweep.</strong></summary>

Reference counting frees an object as soon as its count reaches 0, but it works on every reference change and cannot free a cycle. Mark and sweep searches from the roots and frees everything it did not reach, so cycles are no problem. It runs from time to time, and a simple version pauses the program while it runs.

</details>

<details>
<summary><strong>Q4. What are external and internal fragmentation?</strong></summary>

External fragmentation means the free memory is split into holes that are each too small for a request. Internal fragmentation means space is wasted inside a block that is bigger than needed. Merging neighbours and compaction fight the first. Block sizes that fit the requests better reduce the second.

</details>

<details>
<summary><strong>Q5. How can free() merge a block with its neighbours in O(1)?</strong></summary>

With boundary tags: every block stores its size and a free flag at both ends. From the freed block, I read the footer just before it and the header just after it. If a neighbour is free, I remove it from the doubly linked free list and write one larger block.

</details>
