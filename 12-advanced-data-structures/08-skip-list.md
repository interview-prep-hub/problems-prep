# Skip List

> **Level:** Advanced · **Priority:** T2 · **Time:** 120 min · **Read first:** [Singly linked list](../03-linked-lists-stacks-queues/01-singly-linked-list.md), [Big-O from zero](../00-start-here/03-big-o-from-zero.md) · **Next:** [LCA and binary lifting](09-lca-and-binary-lifting.md)

A skip list is a sorted linked list with extra "express lanes" on top. It searches, inserts and deletes in O(log n) time on average, and it needs no tree rotations (the pointer changes that keep a balanced tree low). This chapter shows how it works, why it is fast, and where Redis uses it.

## Quick revision

- A **skip list** keeps values sorted in several linked lists stacked on top of each other. Each list is a **level**.
- **Level 0** (the bottom) holds every value. Each higher level holds only some of the values from the level below.
- A node's **height** is the number of levels it is on. It is chosen **at random** when the node is inserted, and it never changes.
- The usual rule: start at height 1, then keep flipping a coin and add 1 for each head. Stop at a tail or at a maximum height.
- With a fair coin (p = 1/2), about half of the nodes reach level 1, a quarter reach level 2, and so on.
- **Search:** start at the top left. Move right while the next value is **smaller** than the target. Otherwise go down one level.
- **Insert:** during the walk, remember on each level the last node before the new value. Call this array `update`. Then link the new node after those nodes.
- **Delete:** do the same walk. If the value is present, `update[0]->next[0]` holds it. Unlink that node on every level below its height.
- Search, insert and delete take **O(log n) time on average** and O(n) in the worst case.
- "On average" is over the random heights. A bad input order cannot cause the worst case if nobody can predict the heights.
- Space is O(n) on average: 1 / (1 - p) pointers per node, which is 2 for p = 1/2.
- All values in order, or all values in a range, are easy: find the start, then walk level 0.
- **Redis sorted sets** (large ones) use a hash table plus a skip list.
- In a C++ interview, use `std::set` or `std::multiset` unless you are asked to build the structure.

## How to recognize it

A skip list is an **ordered set**: a collection that stays sorted while you add and remove values. Ask these four questions.

1. Does the collection **change** while you use it?
2. Do insert, delete and search all need to be faster than O(n)?
3. Do you need **order** questions, such as "the next larger value" or "all values from a to b"?
4. Must you **build** the structure yourself, or explain how a system builds it?

If answers 1 to 3 are yes and answer 4 is no, use `std::set`, `std::multiset` or `std::map` from the library. If all four are yes, a skip list is a very good choice, because it is much shorter to write than a self-balancing tree.

| Words in the problem | What they tell you |
|---|---|
| "design a skiplist" | Build the whole structure ([P1](#p1-design-skiplist-leetcode-1206-hard)) |
| "implement a sorted set without a library", "no tree rotations" | A skip list is the short way to get O(log n) on average |
| "sorted set", "leaderboard", "ranking by score" | A hash map from member to score, plus an ordered structure by score. This is the Redis design (section 8) |
| "all items with a score between a and b" | Find the first item with score at least a, then walk level 0 |
| "rank of a player", "the k-th item" in your own structure | A skip list that stores a span (jump length) on each pointer (section 8) |
| "probabilistic alternative to a balanced tree" | This is the usual description of a skip list |
| "many threads read and insert into a sorted map" | Concurrent skip lists are a common answer. Java has `ConcurrentSkipListMap` |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Only "is x present?" or "value of key x" | [Hash table](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) | It is O(1) on average. Keeping order costs more, and you do not need it. |
| Only the smallest or the largest item | [Heap](../07-trees/11-heap-from-zero.md) | A heap is simpler, and its top is always ready. |
| The data never changes after loading | Sorted array and [binary search](../04-sorting-searching/06-binary-search-basics.md) | Same O(log n) search, with less memory and no pointers. |
| An ordered set in C++, and the library is allowed | [Ordered set patterns](../05-core-patterns/19-ordered-set-patterns.md) | `std::set` is already written and tested. |
| O(log n) must hold in the **worst** case | [AVL tree](../07-trees/07-avl-tree.md) or [red-black tree](../07-trees/08-red-black-tree.md) | A skip list is only fast on average. |
| "k-th smallest" with inserts, and GCC extensions are allowed | [Order statistics tree](07-order-statistics-and-pbds.md) | It counts ranks for you. |
| Range sums over fixed positions with updates | [Fenwick tree](03-fenwick-tree.md) or [segment tree](01-segment-tree.md) | You need totals over index ranges, not sorted values. |
| Sorted data on disk | [B-tree and B+ tree](../07-trees/10-b-tree-and-b-plus-tree.md) | They keep many keys in one disk page, so they need fewer reads. |

## 1. The idea in plain English

Think of a city with two train lines on the same track. The **local** train stops at every station. The **express** train stops at only a few. To reach your station, you ride the express as far as you can without passing your stop. Then you change to the local train for the last part.

A plain sorted linked list is only the local train. To find 50 in this list, you must visit 10, 20, 30, 40 and then 50:

```text
head -> 10 -> 20 -> 30 -> 40 -> 50 -> 60 -> null
```

You cannot use binary search here, because a linked list cannot jump to its middle. So add express lanes:

```text
level 2   head -------------------> 40 -------------> null
level 1   head -------> 20 -------> 40 -------> 60 -> null
level 0   head -> 10 -> 20 -> 30 -> 40 -> 50 -> 60 -> null
```

Read the picture like this:

- Every level is a sorted linked list.
- A value that is on several levels is **one node** with several `next` pointers. The node 40 has three of them.
- `head` is a **sentinel**: a fake first node that holds no value. It is on every level, so each level has a start.
- If a node is on level 2, it is also on levels 1 and 0.

Now search for 50. Start at `head` on the top level. At each step, look at the next node on your level. If its value is smaller than 50, move right. If not, go down one level.

| Step | Level | You are at | Next node here | Action |
|---|---|---|---|---|
| 1 | 2 | head | 40 | 40 < 50, so move right |
| 2 | 2 | 40 | null | nothing to the right, so go down |
| 3 | 1 | 40 | 60 | 60 is not smaller than 50, so go down |
| 4 | 0 | 40 | 50 | 50 is not smaller than 50, so stop |

You stop on the last node that is **smaller** than the target. The target, if it exists, is the very next node on level 0. Here that node is 50, so the answer is "found". The walk moved to the right only once, because the express lane jumped over 10, 20 and 30.

Why do we move right only while the next value is **smaller**, and not "smaller or equal"? Because delete uses the same walk. It must stop just **before** the value, so that it can change the pointer that leads to it.

## 2. Random levels

### Why not a perfect pattern

The best shape would be: every second node is on level 1, every second node of level 1 is on level 2, and so on. Search would then halve the work at each level, just like binary search.

The problem is insert. One new node near the front changes which nodes are "every second one". Repairing the pattern would take O(n) work.

So a skip list gives up the perfect pattern. Each new node picks its own height **by chance**, and no other node ever changes. The shape is not perfect, but it is good on average.

### The coin flip rule

Start with height 1. Flip a coin. For each head, add 1 to the height. Stop at the first tail.

| Coin flips | Height | Chance (fair coin) | Is on levels |
|---|---|---|---|
| T | 1 | 1/2 | 0 |
| H T | 2 | 1/4 | 0, 1 |
| H H T | 3 | 1/8 | 0, 1, 2 |
| H H H T | 4 | 1/16 | 0, 1, 2, 3 |

So with 16 nodes you expect about 16 on level 0, 8 on level 1, 4 on level 2, 2 on level 3 and 1 on level 4. A real run can differ from this, and that is fine.

In general, the coin shows a head with chance **p**. A node on level i is also on level i + 1 with chance p. The common choices are p = 1/2 and p = 1/4.

```cpp snippet
int randomHeight() {
    int height = 1;                                      // every node is on level 0
    while (height < MAX_LEVEL && (rng() & 1u)) height++; // a 1 bit means "head"
    return height;
}
```

`MAX_LEVEL` is a fixed limit, so that `head` can have a fixed number of pointers. With p = 1/2, a limit of 16 suits up to about 2^16 = 65,536 values. A limit of 20 suits about a million. With more values than that, the list is still correct, but the top level grows long and search slows down.

`rng` is a random number generator, such as `mt19937`. Keep **one** generator inside the structure and use it for every node.

## 3. Insert

Insert has three steps.

1. **Walk** as in search. On each level, when you are about to go down, write the current node into `update[level]`. This is the last node on that level with a smaller value.
2. **Pick a height** for the new node.
3. **Link** the new node after `update[i]`, on every level i below its height.

`update` is needed because a singly linked list cannot go backwards. The pointers that must change belong to the nodes **before** the new one.

Insert 35 into the list from section 1. Say the coin shows head, then tail, so the height is 2.

| Level | The walk on this level | `update[level]` |
|---|---|---|
| 2 | stays at head, because 40 is not smaller than 35 | head |
| 1 | head to 20, then stops before 40 | 20 |
| 0 | starts at 20, moves to 30, then stops before 40 | 30 |

Notice that level 0 starts at 20, not at `head`. The walk never starts over.

The height is 2, so you link on levels 0 and 1 only. On each of them, first copy the old pointer into the new node. Then point the earlier node at the new node.

```cpp snippet
for (int i = 0; i < height; i++) {
    node->next[i] = update[i]->next[i];  // first: remember what comes after
    update[i]->next[i] = node;           // then: hook the new node in
}
```

The list after `insert(35)`:

```text
level 2   head -------------------------> 40 -------------> null
level 1   head -------> 20 -------> 35 -> 40 -------> 60 -> null
level 0   head -> 10 -> 20 -> 30 -> 35 -> 40 -> 50 -> 60 -> null
```

If the new node is **taller** than every node in the list, its extra levels are empty so far. On those levels, the node before it is `head`.

**Duplicates.** Say 35 is inserted again. The walk stops before the first 35, so the new copy goes in front of the old one. This is true on every level that the new node joins. So equal values keep the same relative order on all levels.

## 4. Delete

Delete uses the same walk and the same `update` array.

1. Walk, and fill `update`.
2. Let `target = update[0]->next[0]`. If it is null or holds another value, the value is not in the list. Return `false`.
3. On every level i below the height of the target, make `update[i]` skip the target.
4. Free the target.

```cpp snippet
for (int i = 0; i < (int)target->next.size(); i++) { // only the levels the target is on
    update[i]->next[i] = target->next[i];
}
delete target;
```

Why is it safe to assume that `update[i]->next[i]` is the target on all those levels? The target is the **first** node on level 0 whose value is not smaller than the one you erase. Every higher level keeps the same order and only leaves some nodes out. So on each level that has the target, it is still the first such node, which is the one right after `update[i]`. This stays true with duplicates.

Erase 40 from the list above. Node 40 has height 3.

| Level | `update[level]` | Next node there | Change |
|---|---|---|---|
| 0 | 35 | 40 (the target) | 35 now points to 50 |
| 1 | 35 | 40 (the target) | 35 now points to 60 |
| 2 | head | 40 (the target) | head now points to null |

```text
level 1   head -------> 20 -------> 35 -------> 60 -> null
level 0   head -> 10 -> 20 -> 30 -> 35 -> 50 -> 60 -> null
```

Level 2 is now empty, so the list uses only two levels. Later walks start at level 1.

## 5. Full implementation

This class stores `int` values and allows duplicates, like `std::multiset`.

| Operation | What it does |
|---|---|
| `insert(v)` | adds one copy of v |
| `erase(v)` | removes one copy of v, returns `false` if there is none |
| `contains(v)` | is v present? |
| `lowerBound(v)` | the smallest value that is at least v, if there is one |
| `range(low, high)` | all values from low to high, in order |
| `size()`, `empty()` | how many values are stored |

The state after each operation, with the heights chosen by hand. Compare it with the pictures above.

```text
operation              level 0                  level 1        level 2
start                  -                        -              -
insert 40, height 3    40                       40             40
insert 20, height 2    20 40                    20 40          40
insert 60, height 2    20 40 60                 20 40 60       40
insert 10, height 1    10 20 40 60              20 40 60       40
insert 30, height 1    10 20 30 40 60           20 40 60       40
insert 50, height 1    10 20 30 40 50 60        20 40 60       40
contains(50) -> true   no change
insert 35, height 2    10 20 30 35 40 50 60     20 35 40 60    40
erase(40) -> true      10 20 30 35 50 60        20 35 60       -
erase(99) -> false     no change
lowerBound(36) -> 50   no change
range(15, 35)          returns 20 30 35, no change
```

The program below checks every row of this table. Then it runs thousands of random operations and compares each answer with `std::multiset`. After every step, `valid()` checks the shape of the list.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SkipList {
    struct Node {
        int val;
        vector<Node*> next;  // next[i] is the following node on level i
        Node(int value, int height) : val(value), next(height, nullptr) {}
    };

public:
    static constexpr int MAX_LEVEL = 20;  // with p = 1/2, enough for about a million values

    SkipList() : head(new Node(0, MAX_LEVEL)) {}  // the value inside head is never read

    ~SkipList() {
        Node* cur = head;
        while (cur) {  // level 0 reaches every node exactly once
            Node* after = cur->next[0];
            delete cur;
            cur = after;
        }
    }

    SkipList(const SkipList&) = delete;  // a plain copy would free the same nodes twice
    SkipList& operator=(const SkipList&) = delete;

    void insert(int val) { insertWithHeight(val, randomHeight()); }

    // Public so that the demo can choose heights. Needs 1 <= height <= MAX_LEVEL.
    void insertWithHeight(int val, int height) {
        vector<Node*> update = predecessors(val);
        Node* node = new Node(val, height);
        for (int i = 0; i < height; i++) {
            node->next[i] = update[i]->next[i];
            update[i]->next[i] = node;
        }
        levels = max(levels, height);
        total++;
    }

    bool erase(int val) {
        vector<Node*> update = predecessors(val);
        Node* target = update[0]->next[0];
        if (!target || target->val != val) return false;
        for (int i = 0; i < (int)target->next.size(); i++) {
            update[i]->next[i] = target->next[i];
        }
        delete target;
        while (levels > 1 && !head->next[levels - 1]) levels--;  // skip empty levels later
        total--;
        return true;
    }

    bool contains(int val) const {
        Node* node = predecessors(val)[0]->next[0];
        return node && node->val == val;
    }

    optional<int> lowerBound(int val) const {
        Node* node = predecessors(val)[0]->next[0];
        if (!node) return nullopt;
        return node->val;
    }

    vector<int> range(int low, int high) const {
        vector<int> result;
        Node* cur = predecessors(low)[0]->next[0];  // jump to the start, then walk level 0
        for (; cur && cur->val <= high; cur = cur->next[0]) result.push_back(cur->val);
        return result;
    }

    int size() const { return total; }
    bool empty() const { return total == 0; }
    int levelsInUse() const { return levels; }

    vector<int> level(int i) const {  // for demos and tests
        vector<int> result;
        for (Node* cur = head->next[i]; cur; cur = cur->next[i]) result.push_back(cur->val);
        return result;
    }

    bool valid() const {
        int found = 0;
        for (Node* cur = head->next[0]; cur; cur = cur->next[0]) {
            if (cur->next[0] && cur->val > cur->next[0]->val) return false;  // not sorted
            found++;
        }
        for (int i = 1; i < MAX_LEVEL; i++) {
            // Level i must hold exactly the nodes taller than i, in level 0 order.
            Node* expected = head->next[i];
            for (Node* cur = head->next[0]; cur; cur = cur->next[0]) {
                if ((int)cur->next.size() <= i) continue;
                if (expected != cur) return false;
                expected = expected->next[i];
            }
            if (expected) return false;
        }
        bool topIsUsed = levels == 1 || head->next[levels - 1];
        bool aboveIsEmpty = levels == MAX_LEVEL || !head->next[levels];
        return found == total && topIsUsed && aboveIsEmpty;
    }

private:
    Node* head;  // sentinel that is on every level
    int levels = 1;
    int total = 0;
    mt19937 rng{2024};  // one generator for the whole list; a fixed seed repeats test runs

    int randomHeight() {
        int height = 1;
        while (height < MAX_LEVEL && (rng() & 1u)) height++;
        return height;
    }

    // update[i] = the last node on level i with a value smaller than val, or head.
    vector<Node*> predecessors(int val) const {
        vector<Node*> update(MAX_LEVEL, head);  // levels not in use yet keep head
        Node* cur = head;
        for (int i = levels - 1; i >= 0; i--) {
            while (cur->next[i] && cur->next[i]->val < val) cur = cur->next[i];
            update[i] = cur;  // cur stays here when we go down
        }
        return update;
    }
};

int main() {
    SkipList list;
    assert(list.empty() && !list.contains(10) && !list.erase(10) && !list.lowerBound(0));

    auto shows = [&list](vector<int> l0, vector<int> l1, vector<int> l2) {
        return list.valid() && list.level(0) == l0 && list.level(1) == l1 && list.level(2) == l2;
    };
    list.insertWithHeight(40, 3);
    assert(shows({40}, {40}, {40}));
    list.insertWithHeight(20, 2);
    assert(shows({20, 40}, {20, 40}, {40}));
    list.insertWithHeight(60, 2);
    assert(shows({20, 40, 60}, {20, 40, 60}, {40}));
    list.insertWithHeight(10, 1);
    assert(shows({10, 20, 40, 60}, {20, 40, 60}, {40}));
    list.insertWithHeight(30, 1);
    assert(shows({10, 20, 30, 40, 60}, {20, 40, 60}, {40}));
    list.insertWithHeight(50, 1);
    assert(shows({10, 20, 30, 40, 50, 60}, {20, 40, 60}, {40}));
    assert(list.contains(50) && !list.contains(55));
    list.insertWithHeight(35, 2);
    assert(shows({10, 20, 30, 35, 40, 50, 60}, {20, 35, 40, 60}, {40}));
    assert(list.erase(40) && list.levelsInUse() == 2);
    assert(shows({10, 20, 30, 35, 50, 60}, {20, 35, 60}, {}));
    assert(!list.erase(99) && list.size() == 6);
    assert(list.lowerBound(36) == 50 && !list.lowerBound(61));
    assert((list.range(15, 35) == vector<int>{20, 30, 35}));
    for (int val : {10, 20, 30, 35, 50, 60}) assert(list.erase(val));
    assert(list.empty() && list.levelsInUse() == 1 && list.valid());

    // Random test against std::multiset. The small value range creates many duplicates.
    SkipList tested;
    multiset<int> model;
    mt19937 gen(7);
    for (int step = 0; step < 3000; step++) {
        int val = (int)(gen() % 60);
        int op = (int)(gen() % 4);
        if (op <= 1) {
            tested.insert(val);
            model.insert(val);
        } else if (op == 2) {
            auto it = model.find(val);
            assert(tested.erase(val) == (it != model.end()));
            if (it != model.end()) model.erase(it);  // erase one copy, not all of them
        } else {
            assert(tested.contains(val) == (model.count(val) > 0));
            auto it = model.lower_bound(val);
            optional<int> expected;
            if (it != model.end()) expected = *it;
            assert(tested.lowerBound(val) == expected);
            vector<int> slice(it, model.upper_bound(val + 5));
            assert(tested.range(val, val + 5) == slice);
        }
        assert(tested.valid() && tested.size() == (int)model.size());
        assert(tested.level(0) == vector<int>(model.begin(), model.end()));
    }
    cout << "All tests passed\n";
}
```

Notes on the code:

- `predecessors` is the whole idea. `insert`, `erase`, `contains`, `lowerBound` and `range` all start with it.
- `range` costs O(log n + m) on average, where m is the number of values it returns.
- `update[0]` is the largest value smaller than `val`, unless it is `head`. So "the value just before" costs nothing extra.
- A fixed seed is good for tests. If a user could guess your random numbers and attack the structure, seed the generator from `random_device`.

## 6. Why it is O(log n) on average

"On average" here means: averaged over the **random heights**, for any fixed series of operations. The input order does not matter. Adding 1, 2, 3, 4, 5 in sorted order turns a [plain binary search tree](../07-trees/06-bst-from-zero.md) into a chain, but it does nothing bad to a skip list.

The argument has two parts. Let n be the number of values, and take p = 1/2 first.

### Part 1: there are about log2 n useful levels

A node is on level i with chance p^i. So with n nodes, level i holds n * p^i nodes on average.

| Level | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Nodes on average, n = 16 | 16 | 8 | 4 | 2 | 1 |

The count halves at each level. At level log2 n, only about **one** node is left. Higher levels are usually empty or nearly empty.

### Part 2: each level costs only a few moves

Follow the search path **backwards**. Start at the node where the search stopped on level 0, and go back to the top left.

You are at a node on level i. What did the search do just before it was here?

- If this node **also exists on level i + 1**, the search came **down** from there. So going backwards, you go **up**.
- If it does not, the search came from the **left**. So you go **left**.

The first rule is true for this reason. On level i + 1, the search moved right as far as it could, to the last node there that is smaller than the target. Then it went down. So every node it reached later, on level i, does not exist on level i + 1.

Now the chance. A node on level i is also on level i + 1 with chance p = 1/2, independently of the other nodes. So at each node of the backward walk you "flip a coin": heads, go up; tails, go left. On average you need 2 flips to get a head. That is **2 moves for each level you climb**: one to the left and one up. (Reaching `head` ends the left moves early, which only helps.)

### Put them together

- Climbing the first log2 n levels takes about 2 * log2 n moves on average.
- Above that, only about one node is expected, on a few more levels. This adds only a constant.

So search takes **O(log n) on average**. For a million values, log2 n is about 20, so the estimate is about 40 moves, plus a few. A plain linked list may need a million.

Insert and delete do one such walk. Then they change as many pointers as the node is tall, which is 2 on average. So they are also O(log n) on average.

### The worst case

With bad luck, every node gets height 1. Then the skip list is a plain linked list, and search is O(n). For n nodes the chance of exactly that is (1/2)^n, which is tiny even for n = 100.

Values picked without knowing the random numbers cannot force it, because values do not choose heights. But someone who can **predict** the heights can pick bad values. Someone who can **see** them could delete all the tall nodes. So keep the seed and the heights private.

### Space and the choice of p

Each node has 1 / (1 - p) pointers on average. The same argument for a general p gives about 1/p moves per level, over about log n levels in base 1/p.

| p | Pointers per node | Estimated moves for a search |
|---|---|---|
| 1/2 | 2 | 2 * log2 n |
| 1/4 | about 1.33 | 4 * log4 n, which is also 2 * log2 n |

So p = 1/4 saves memory for about the same estimate. The price is that the cost of single searches varies more. Total space is O(n) on average.

## 7. Compared with other structures

| Structure | Search | Insert and delete | Walk values in order | Note |
|---|---|---|---|---|
| Skip list | O(log n) average, O(n) worst | O(log n) average, O(n) worst | yes, along level 0 | random, no rotations |
| AVL or red-black tree | O(log n) worst | O(log n) worst | yes, in-order walk | rotations keep it balanced |
| Sorted `vector` | O(log n) | O(n), because items shift | yes, very fast | smallest memory |
| Sorted linked list | O(n) | O(n) to find the place | yes | a skip list without express lanes |
| Hash table | O(1) average, O(n) worst | O(1) average, O(n) worst | no | no order at all |

A skip list is also popular in **concurrent** programs, where many threads use it at once. An insert changes only a few pointers next to the new node. There is no rotation that rearranges part of a tree. This makes locking small parts, or updating without locks, easier to design. It is still hard code to get right.

## 8. Redis sorted sets and ranks

A Redis **sorted set** holds unique members, and each member has a numeric **score**. The members are kept in score order. Equal scores are ordered by the member's bytes. A game leaderboard is the usual example.

```text
ZADD board 70 ann
ZADD board 90 bob
ZADD board 80 eve
order by score:   ann(70), eve(80), bob(90)
ZSCORE board eve  -> 80
ZRANK board bob   -> 2      (counting from 0)
```

A **large** sorted set is two structures that hold the same members:

| Structure | Maps or orders | Serves |
|---|---|---|
| Hash table | member to score | "what is the score of eve?" in O(1) on average |
| Skip list | ordered by (score, member) | add, remove and rank in O(log n) on average; a range of m members in O(log n + m) |

Neither one is enough alone. The hash table has no order. The skip list cannot find a member quickly without knowing its score. To change a score, look up the old score in the hash table. That tells you where the member is in the skip list, so you can move it.

A **small** sorted set is stored differently, as one compact block of memory that is searched from the start. Redis switches to the pair above when the set grows past a configured limit.

The Redis skip list uses p = 1/4. Its level 0 also has backward pointers, for reading in reverse. The reasons its author has given for a skip list over a balanced tree are roughly these: range reads are a simple walk along a list, the code is simpler to write and debug, and p lets you trade memory for speed.

Other well-known users: the in-memory write buffer of LevelDB, and Java's `ConcurrentSkipListMap`.

### Ranks: store a span on each pointer

The **rank** of a value is its position in sorted order. To find the rank of 50 quickly, store a **span** on each pointer: the number of level 0 steps that it jumps over. Here are the spans for the list from section 1.

```text
level 2   head -------------------------4-> 40
level 1   head ---------2-> 20 ---------2-> 40 ---------2-> 60
level 0   head -1-> 10 -1-> 20 -1-> 30 -1-> 40 -1-> 50 -1-> 60
```

**Rank of 50** (counting from 1): walk to 50 and add the spans of the pointers you follow.

| Level | Pointer followed | Span | Rank so far |
|---|---|---|---|
| 2 | head to 40 | 4 | 4 |
| 1 | none, because 60 is past 50 | | 4 |
| 0 | 40 to 50 | 1 | 5 |

**The 3rd value:** follow a pointer only if the total stays at most 3.

| Level | Try | New total | Follow it? |
|---|---|---|---|
| 2 | head to 40, span 4 | 4 | no, too far |
| 1 | head to 20, span 2 | 2 | yes |
| 1 | 20 to 40, span 2 | 4 | no |
| 0 | 20 to 30, span 1 | 3 | yes, and 30 is the answer |

Both are O(log n) on average. Insert and delete must keep the spans right. For example, inserting 35 with height 2 splits the level 1 pointer from 20 to 40 (span 2) into 20 to 35 (span 2) and 35 to 40 (span 1). The level 2 pointer jumps over the new node, so its span grows from 4 to 5.

## 9. Solved problems

### P1. Design Skiplist ([LeetCode 1206](https://leetcode.com/problems/design-skiplist/), Hard)

**Problem:** Build a class with `search(target)`, `add(num)` and `erase(num)` without a library skip list. Duplicates are allowed, and `erase` removes one copy or returns `false`. Values are from 0 to 20,000, and there are at most 50,000 calls.

**Example:** after `add(5)`, `add(2)`, `add(8)`, `add(5)`: `search(5)` is true and `search(3)` is false. `erase(5)` is true, and `search(5)` is still true, because one copy is left.

**Pattern:** Skip list

**How to recognize it:** The title names it. The shape under the name is what to learn: add, erase and search, each in about O(log n), with duplicates, and the structure built by hand. That is an ordered multiset, and a skip list is the shortest way to write one.

**Brute force:** One sorted linked list. Every call may walk the whole list, so it is O(n) per call and O(q^2) for q calls. A sorted `vector` finds a value in O(log n), but inserting and erasing still shift O(n) items.

**Key idea:** The class from section 5, made shorter. It does not track how many levels are in use. Every walk starts at the top of `head`, and an empty level costs only one step down. 16 levels are enough, because 2^16 is more than 50,000.

**Dry run:** the heights here are chosen to show the tricky case. `5*` is the second copy of 5.

| Call | Height | `before[0]` | Result | Level 0 | Level 1 | Level 2 |
|---|---|---|---|---|---|---|
| `add(5)` | 1 | head | | 5 | - | - |
| `add(2)` | 2 | head | | 2 5 | 2 | - |
| `add(8)` | 1 | 5 | | 2 5 8 | 2 | - |
| `add(5)` | 3 | 2 | | 2 5* 5 8 | 2 5* | 5* |
| `search(5)` | | 2 | true | same | same | same |
| `search(3)` | | 2 | false, next is 5* | same | same | same |
| `erase(5)` | | 2 | true, removes 5* | 2 5 8 | 2 | - |
| `search(5)` | | 2 | true | 2 5 8 | 2 | - |
| `erase(5)` | | 2 | true, removes 5 | 2 8 | 2 | - |
| `search(5)` | | 2 | false, next is 8 | 2 8 | 2 | - |
| `erase(5)` | | 2 | false | 2 8 | 2 | - |

The new copy `5*` lands in **front** of the old 5, because the walk stops before any value equal to 5.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Skiplist {
    static constexpr int MAX_LEVEL = 16;
    struct Node {
        int val;
        vector<Node*> next;
        Node(int value, int height) : val(value), next(height, nullptr) {}
    };
    Node* head = new Node(-1, MAX_LEVEL);  // sentinel; its value is never compared
    mt19937 rng{12345};

    // before[i] = the last node on level i with a value smaller than num, or head.
    vector<Node*> findBefore(int num) {
        vector<Node*> before(MAX_LEVEL);
        Node* cur = head;
        for (int i = MAX_LEVEL - 1; i >= 0; i--) {
            while (cur->next[i] && cur->next[i]->val < num) cur = cur->next[i];
            before[i] = cur;
        }
        return before;
    }

public:
    Skiplist() {}
    Skiplist(const Skiplist&) = delete;
    Skiplist& operator=(const Skiplist&) = delete;

    ~Skiplist() {
        while (head) {
            Node* after = head->next[0];
            delete head;
            head = after;
        }
    }

    bool search(int target) {
        Node* node = findBefore(target)[0]->next[0];
        return node && node->val == target;
    }

    void add(int num) {
        vector<Node*> before = findBefore(num);
        int height = 1;
        while (height < MAX_LEVEL && (rng() & 1u)) height++;
        Node* node = new Node(num, height);
        for (int i = 0; i < height; i++) {
            node->next[i] = before[i]->next[i];
            before[i]->next[i] = node;
        }
    }

    bool erase(int num) {
        vector<Node*> before = findBefore(num);
        Node* target = before[0]->next[0];
        if (!target || target->val != num) return false;
        for (int i = 0; i < (int)target->next.size(); i++) before[i]->next[i] = target->next[i];
        delete target;
        return true;
    }
};

int main() {
    Skiplist list;
    assert(!list.search(0) && !list.erase(0));  // empty list
    for (int num : {5, 2, 8, 5}) list.add(num);
    assert(list.search(5) && !list.search(3));
    assert(list.erase(5) && list.search(5));  // one copy is left
    assert(list.erase(5) && !list.search(5));
    assert(!list.erase(5) && list.search(2) && list.search(8));

    list.add(0);
    list.add(20000);
    assert(list.search(0) && list.search(20000) && !list.search(19999));

    for (int i = 0; i < 50; i++) list.add(7);  // many copies, with many different heights
    for (int i = 0; i < 50; i++) assert(list.erase(7));
    assert(!list.search(7) && !list.erase(7) && list.search(8));

    Skiplist tested;
    multiset<int> model;
    mt19937 gen(99);
    for (int step = 0; step < 4000; step++) {
        int num = (int)(gen() % 40);
        int op = (int)(gen() % 3);
        if (op == 0) {
            tested.add(num);
            model.insert(num);
        } else if (op == 1) {
            auto it = model.find(num);
            assert(tested.erase(num) == (it != model.end()));
            if (it != model.end()) model.erase(it);
        } else {
            assert(tested.search(num) == (model.count(num) > 0));
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `search`, `add` and `erase` take O(log n) time on average and O(n) in the worst case, where n is the number of stored values. The fixed 16 levels add only a constant. Space is O(n) on average for the nodes and their pointers. Each call uses a temporary array of 16 pointers.

**Edge cases:** calls on an empty list; erasing a missing value; several copies of one value; the values 0 and 20,000.

**Follow-up:** "The values are only 0 to 20,000. Is there a faster way?" Yes. An array of 20,001 counters does all three operations in O(1). It uses the limit on the values, and it stops working for large or unknown values. Say this to the interviewer, then ask whether you should still build the skip list.

## Common pitfalls

1. **Walking with `<=`.** `while (cur->next[i] && cur->next[i]->val <= val)` passes the value you want. `erase` then looks at a larger node and returns `false`. Fix: move only while the next value is **smaller**.
2. **Linking in the wrong order.** `before->next[i] = node; node->next[i] = before->next[i];` makes the node point to itself, and the next walk past it never ends. Fix: set `node->next[i]` first.
3. **Unlinking on all levels.** `target->next[i]` does not exist for `i >= target->next.size()`. Unlinking "any next node with this value" can also remove another copy from an upper level. Fix: loop only up to the height of the target.
4. **No height limit.** A long run of heads gives a height above the size of `head->next`, and you write outside the array. Fix: stop at `MAX_LEVEL`.
5. **A new generator for each insert.** A local `mt19937 rng(5);` inside `randomHeight` gives the same numbers on every call. All nodes get the same height, and the list is as slow as a plain one. Fix: keep one generator as a member.
6. **Forgetting `head` on new levels.** If you track the levels in use, a taller new node needs `update[i] = head` on the extra levels. Fix: fill `update` with `head` before the walk.
7. **Freeing nodes level by level.** A tall node is on several levels, so you would delete it several times. Fix: free along level 0 only.
8. **Saying "O(log n) guaranteed".** It is O(log n) **on average**. The worst case is O(n).

## Practice list

- [ ] [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) (LeetCode 21, Easy): practice relinking pointers in sorted lists.
- [ ] [Remove Duplicates from Sorted List](https://leetcode.com/problems/remove-duplicates-from-sorted-list/) (LeetCode 83, Easy): equal values sit next to each other.
- [ ] [Design Linked List](https://leetcode.com/problems/design-linked-list/) (LeetCode 707, Medium): a sentinel head removes the special cases.
- [ ] [My Calendar I](https://leetcode.com/problems/my-calendar-i/) (LeetCode 729, Medium): check the bookings just before and just after the new start.
- [ ] [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) (LeetCode 981, Medium): find the last time that is not larger than the query.
- [ ] [Design A Leaderboard](https://leetcode.com/problems/design-a-leaderboard/) (LeetCode 1244, Medium, Premium): a map from player to score, plus scores kept in order.
- [ ] [Design a Food Rating System](https://leetcode.com/problems/design-a-food-rating-system/) (LeetCode 2353, Medium): to change a rating, erase the old pair and insert the new one.
- [ ] [Stock Price Fluctuation](https://leetcode.com/problems/stock-price-fluctuation/) (LeetCode 2034, Medium): keep the current prices in an ordered multiset.
- [ ] [Exam Room](https://leetcode.com/problems/exam-room/) (LeetCode 855, Medium): keep taken seats in order and look at each gap.
- [ ] [Contains Duplicate III](https://leetcode.com/problems/contains-duplicate-iii/) (LeetCode 220, Hard): keep the last k values in order and use a lower bound.
- [ ] [Data Stream as Disjoint Intervals](https://leetcode.com/problems/data-stream-as-disjoint-intervals/) (LeetCode 352, Hard): merge the new number with its two neighbors.
- [ ] [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) (LeetCode 295, Hard): two heaps are usual; a skip list with spans also finds the middle rank.
- [ ] [Finding MK Average](https://leetcode.com/problems/finding-mk-average/) (LeetCode 1825, Hard): a window split into three ordered groups, each with a sum.

## Interview questions

<details>
<summary><strong>Q1. Why is search O(log n) on average?</strong></summary>

Each level holds about half of the nodes of the level below, so there are about log2 n useful levels. Follow the search path backwards: at each node you can go up with chance 1/2, because that is the chance that the node also exists one level higher. So you expect about two moves for each level. That gives about 2 log2 n moves, but only on average: the worst case is O(n).

</details>

<details>
<summary><strong>Q2. Why choose heights at random instead of promoting every second node?</strong></summary>

A perfect pattern breaks on every insert or delete, because many nodes change their position in the pattern. Repairing it would cost O(n). A random height is chosen once and never changes, so an update touches only a few pointers. The shape is still good on average, for any input order.

</details>

<details>
<summary><strong>Q3. When would you use a skip list instead of a balanced binary search tree?</strong></summary>

I would pick it when I have to write the structure myself, because there are no rotation cases. It is also attractive for concurrent code, since an update changes only pointers near one node. I would pick a red-black or AVL tree when I need a worst-case O(log n) guarantee. In ordinary C++ code I would use `std::set` or `std::map`.

</details>

<details>
<summary><strong>Q4. Why does a Redis sorted set use a hash table as well as a skip list?</strong></summary>

The two answer different questions. The hash table gives the score of a member in O(1) on average. The skip list keeps members ordered by score, so it can add, remove, find ranks and read ranges. Small sorted sets use a compact block instead of both.

</details>

<details>
<summary><strong>Q5. How would you find the k-th smallest value in a skip list?</strong></summary>

Store on each pointer its span, which is the number of level 0 steps it jumps over. Here k counts from 1 and is at most the size. Start at head on the top level with position 0. Follow a pointer if it is not null and position plus span is at most k. Otherwise go down. You reach position k, in O(log n) on average. The follow-up is that insert and delete must update the spans on every level.

</details>
