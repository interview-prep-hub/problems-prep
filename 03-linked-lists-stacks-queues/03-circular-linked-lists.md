# Circular Linked Lists

> **Level:** Beginner · **Priority:** T2 · **Time:** 150 min · **Read first:** [Singly linked list](01-singly-linked-list.md), [Doubly linked list](02-doubly-linked-list.md) · **Next:** [Linked list problems](04-linked-list-problems.md)

A circular linked list is a linked list whose last node points back to the first node. This chapter shows how to build it, how to walk it safely, and when a ring fits a problem.

## Quick revision

- In a **circular linked list**, the last node's `next` is the first node. In a doubly ring, the first node's `prev` is also the last node.
- One node alone points to **itself**. An empty list has no node at all.
- **Singly ring:** keep a `tail` pointer. The first node is `tail->next`, so both ends are one step away.
- With `tail`, push front, push back, pop front and rotate are O(1). Pop back is O(n).
- **Doubly ring:** keep only `head`. The last node is `head->prev`. Push and pop at both ends are O(1).
- **Walk once around** with `do { ... } while (node != start);`, after checking for an empty list.
- **Delete** needs one extra check: was it the only node? Was it the `tail` or the `head`?
- **Destructor:** cut the ring first, then delete nodes until `nullptr`.
- **Is a list circular?** Use fast and slow pointers. If they meet, walk the loop once and look for `head`.
- **Josephus problem** (every k-th person in a circle leaves): for the winner only, use `w = (w + k) % size` for `size` from 2 to n, starting at `w = 0`. The person is `w + 1`.
- **Sorted ring insert:** look for a normal gap, or the drop from the largest to the smallest value. If one full lap finds neither, all values are equal.

## How to recognize it

Ask these four questions. If the first answer is yes, think of a ring. If any of the others is also yes, a circular **linked** list is a strong choice.

1. After the last item, do you go back to the first item, again and again?
2. Do items **leave** the circle, or join it, while you are going around?
3. Do you change the list at the current position, so that you never search for the place?
4. Do you step both forward and backward, and wrap around at both ends?

| Words in the problem | What they tell you |
|---|---|
| "circular linked list" | The input is a ring. Never wait for `nullptr` |
| "sitting in a circle", "every k-th leaves" | Josephus: a ring for the order, a formula for the winner |
| "round robin", "each gets a time slice in turn" | A ring or a queue of waiting items |
| "repeat playlist", "next and previous song" | A circular doubly linked list with a current pointer |
| "any node of the list may be given" | There is no fixed start. Remember where you began |
| "sorted circular list" | Handle the drop from the maximum back to the minimum |
| "split a circular list" | Fast and slow pointers, then close two rings |
| "rotate the list by k" | Close the list into a ring, then cut it at a new place |

**Not this structure if:**

| You see | Use instead | Why |
|---|---|---|
| "circular array" with nothing removed, or "ring buffer" | Index math `(i + 1) % n`, see [circular queue](08-circular-queue.md) | An array jumps to any position in O(1). A list must walk. |
| Items only leave at the front and join at the back | [Queue](07-queue-from-zero.md) | `std::queue` already does this. Pop an item and push it again. |
| "does this linked list have a cycle" | [Fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md) | The question is about an unknown list, not a structure that you build. |
| "next greater element in a circular array" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | Loop over the array twice. The hard part is the stack, not the circle. |
| Only "who is the last one left" in a counting game | The Josephus formula in [P4](#p4-josephus-problem-with-a-list-and-with-the-recurrence-classic-medium) | You do not need to build the circle at all. |
| The full leaving order, large `n` and `k` | [Order statistics tree](../12-advanced-data-structures/07-order-statistics-and-pbds.md) | It removes by position in O(log n). A ring must walk. |

## 1. The idea in plain English

Think of friends passing a ball around a round table. There is no "last friend": the ball comes back to where it started. When one friend leaves, the two neighbors close the gap, and the game goes on.

A circular linked list is that table. A **node** is one box that holds a value and a pointer called `next`.

```text
straight list:   10 -> 20 -> 30 -> nullptr

circular list:   10 -> 20 -> 30
                  ^           |
                  +-----------+
```

Start at `10` and follow `next` five times. You visit `20`, `30`, `10`, `20`, `30`. The walk never ends by itself. You must decide when to stop. One full trip around the ring is called a **lap**.

Two special shapes need care:

```text
empty list:      tail = nullptr

one node:        10 --+
                 ^    |      10->next is 10 itself
                 +----+
```

## 2. Why keep a tail pointer

In a straight list you keep `head`, a pointer to the first node. Say you keep only `head` in a ring, and you want to add `5` at the front. The last node must now point to `5`. To find the last node, you walk the whole ring. That is O(n).

Now keep `tail`, a pointer to the **last** node. The first node is `tail->next`. You have both ends for free.

```text
      tail->next (the first)    tail (the last)
          |                       |
          v                       v
          10  ->  20  ->  30  ->  40
          ^                       |
          +-----------------------+
```

**Insert 5 at the front** changes two pointers: `node->next = tail->next`, then `tail->next = node`. **Insert at the back** is the same, plus one line: `tail = node`. In a ring, "just after the tail" is both the front and the back. The only difference is which node you call the last one.

So with `tail`, insert at both ends and delete at the front are O(1). With only `head`, all three are O(n) if you only change pointers. Delete at the back is O(n) either way, because you need the node before the last one.

## 3. Walking the ring without looping forever

The straight list habit fails twice here.

| Loop | What happens on a ring |
|---|---|
| `while (node != nullptr)` | Never ends, because no pointer is `nullptr`. |
| `node = head; while (node != head)` | Never starts, because the condition is false at once. |
| `do { ... } while (node != head);` | Correct. It visits the first node, moves, and then checks. |

A `do-while` loop runs its body **before** it tests the condition. So you must check for an empty list first.

```cpp snippet
vector<int> values;
if (tail == nullptr) return values;  // do-while would read a node that does not exist
Node* node = tail->next;
do {
    values.push_back(node->val);
    node = node->next;
} while (node != tail->next);        // back at the first node: one full lap is done
```

A loop that counts `count` nodes is also safe.

## 4. Circular singly linked list: the full class

To delete in a singly list, you need the node before the **victim** (the node to delete). So every delete goes through `removeAfter`, and the special cases are written once.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class CircularList {
    struct Node {
        int val;
        Node* next;
    };
    Node* tail = nullptr;  // the last node. tail->next is the first node
    int count = 0;

    void removeAfter(Node* before) {
        Node* victim = before->next;
        if (victim == before) {
            tail = nullptr;  // it was the only node
        } else {
            before->next = victim->next;
            if (victim == tail) tail = before;
        }
        delete victim;
        count--;
    }

public:
    CircularList() = default;
    CircularList(const CircularList&) = delete;             // a copy would share the nodes
    CircularList& operator=(const CircularList&) = delete;  // and delete them twice

    ~CircularList() {
        if (tail == nullptr) return;
        Node* node = tail->next;
        tail->next = nullptr;  // cut the ring first, so that the walk has an end
        while (node != nullptr) {
            Node* after = node->next;
            delete node;
            node = after;
        }
    }

    int size() const { return count; }

    void pushFront(int x) {
        Node* node = new Node{x, nullptr};
        if (tail == nullptr) {
            node->next = node;  // one node points to itself
            tail = node;
        } else {
            node->next = tail->next;
            tail->next = node;
        }
        count++;
    }

    void pushBack(int x) {
        pushFront(x);       // x now sits just after tail
        tail = tail->next;  // so call it the last node instead of the first
    }

    bool popFront(int& value) {  // false when the list is empty
        if (tail == nullptr) return false;
        value = tail->next->val;
        removeAfter(tail);
        return true;
    }

    bool popBack(int& value) {
        if (tail == nullptr) return false;
        Node* before = tail;
        while (before->next != tail) before = before->next;  // O(n): there is no prev pointer
        value = tail->val;
        removeAfter(before);
        return true;
    }

    bool remove(int x) {  // deletes the first node that holds x
        if (tail == nullptr) return false;
        Node* before = tail;  // so the first node checked is the first node of the list
        do {
            if (before->next->val == x) {
                removeAfter(before);
                return true;
            }
            before = before->next;
        } while (before != tail);
        return false;
    }

    int indexOf(int x) const {  // -1 when x is not in the list
        if (tail == nullptr) return -1;
        Node* node = tail->next;
        int index = 0;
        do {
            if (node->val == x) return index;
            node = node->next;
            index++;
        } while (node != tail->next);
        return -1;
    }

    void rotate() {  // the first node becomes the last one
        if (tail != nullptr) tail = tail->next;
    }

    vector<int> toVector() const {
        vector<int> values;
        if (tail == nullptr) return values;
        Node* node = tail->next;
        do {
            values.push_back(node->val);
            node = node->next;
        } while (node != tail->next);
        return values;
    }
};

int main() {
    CircularList list;
    int value = 0;
    // is(...) shows the state of the list after each operation.
    auto is = [&](const vector<int>& expected) { return list.toVector() == expected; };

    list.pushBack(20);  assert(is({20}));
    list.pushBack(30);  assert(is({20, 30}));
    list.pushFront(10);  assert(is({10, 20, 30}));
    list.pushBack(40);  assert(is({10, 20, 30, 40}));
    list.rotate();  assert(is({20, 30, 40, 10}));
    assert(list.popFront(value) && value == 20);  assert(is({30, 40, 10}));
    assert(list.popBack(value) && value == 10);  assert(is({30, 40}));
    assert(list.indexOf(40) == 1 && list.indexOf(99) == -1);
    assert(list.remove(40));  assert(is({30}));  // removes the tail
    assert(!list.remove(99));  assert(is({30}));
    assert(list.remove(30));  assert(is({}));    // removes the only node
    assert(!list.popFront(value) && !list.popBack(value) && list.size() == 0);
    list.pushFront(7);  assert(is({7}));   // works after being empty
    cout << "All tests passed\n";
}
```

**Why `rotate` is so cheap:** no node moves. With `tail = 30`, the ring reads as `[10, 20, 30]`. Move `tail` to `10`, and it reads as `[20, 30, 10]`.

**Complexity:** `popBack`, `remove`, `indexOf`, `toVector` and the destructor are O(n), up to one full lap. The other operations are O(1). The list uses O(n) memory.

## 5. Circular doubly linked list: the full class

Now every node also has `prev`. The ring goes both ways.

```text
          +----------------------------------+
          |                                  |
          +--> [10] <--> [20] <--> [30] <----+
                ^
                head          head->prev is 30, the last node
```

Here `head` is enough, because `head->prev` is the last node at no cost. **Insert before `pos`** changes four pointers:

```text
node->prev = pos->prev      node->next = pos
pos->prev->next = node      pos->prev = node     (this one comes last)
```

`pos->prev = node` overwrites the old neighbor, so do it after every line that reads `pos->prev`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class CircularDoublyList {
public:
    struct Node {
        int val;
        Node* prev;
        Node* next;
    };

    CircularDoublyList() = default;
    CircularDoublyList(const CircularDoublyList&) = delete;
    CircularDoublyList& operator=(const CircularDoublyList&) = delete;

    ~CircularDoublyList() {
        if (head == nullptr) return;
        head->prev->next = nullptr;  // cut the ring after the last node
        while (head != nullptr) {
            Node* after = head->next;
            delete head;
            head = after;
        }
    }

    int size() const { return count; }

    // Puts a new node just before pos. pos is nullptr only when the list is empty.
    Node* insertBefore(Node* pos, int x) {
        Node* node = new Node{x, nullptr, nullptr};
        if (pos == nullptr) {
            node->prev = node->next = node;
            head = node;
        } else {
            node->prev = pos->prev;
            node->next = pos;
            pos->prev->next = node;
            pos->prev = node;
        }
        count++;
        return node;
    }

    Node* pushBack(int x) { return insertBefore(head, x); }  // before the first = after the last

    Node* pushFront(int x) {
        head = insertBefore(head, x);  // same place, but now call the new node the first
        return head;
    }

    void erase(Node* node) {  // O(1). node must belong to this list
        if (node->next == node) {
            head = nullptr;  // it was the only node
        } else {
            node->prev->next = node->next;
            node->next->prev = node->prev;
            if (node == head) head = node->next;
        }
        delete node;
        count--;
    }

    bool popFront(int& value) {
        if (head == nullptr) return false;
        value = head->val;
        erase(head);
        return true;
    }

    bool popBack(int& value) {
        if (head == nullptr) return false;
        value = head->prev->val;
        erase(head->prev);  // O(1): the last node is one step behind the first
        return true;
    }

    Node* find(int x) const {  // first node that holds x, or nullptr
        if (head == nullptr) return nullptr;
        Node* node = head;
        do {
            if (node->val == x) return node;
            node = node->next;
        } while (node != head);
        return nullptr;
    }

    bool remove(int x) {
        Node* node = find(x);
        if (node == nullptr) return false;
        erase(node);
        return true;
    }

    void rotateForward() { if (head != nullptr) head = head->next; }
    void rotateBackward() { if (head != nullptr) head = head->prev; }

    // One lap of values: forward from the first node, or backward from the last.
    vector<int> values(bool backward = false) const {
        vector<int> result;
        if (head == nullptr) return result;
        Node* start = backward ? head->prev : head;
        Node* node = start;
        do {
            result.push_back(node->val);
            node = backward ? node->prev : node->next;
        } while (node != start);
        return result;
    }

private:
    Node* head = nullptr;
    int count = 0;
};

int main() {
    CircularDoublyList list;
    int value = 0;
    auto is = [&](const vector<int>& expected) { return list.values() == expected; };

    list.pushBack(20);  assert(is({20}));
    list.pushBack(40);  assert(is({20, 40}));
    list.pushFront(10);  assert(is({10, 20, 40}));
    list.insertBefore(list.find(40), 30);  assert(is({10, 20, 30, 40}));
    assert((list.values(true) == vector<int>{40, 30, 20, 10}));
    list.rotateForward();  assert(is({20, 30, 40, 10}));
    list.rotateBackward();  assert(is({10, 20, 30, 40}));
    list.erase(list.find(20));  assert(is({10, 30, 40}));
    assert(list.popFront(value) && value == 10);  assert(is({30, 40}));
    assert(list.popBack(value) && value == 40);  assert(is({30}));
    assert(!list.remove(99));  assert(is({30}));
    assert(list.remove(30));  assert(is({}));  // the only node
    assert(!list.popBack(value) && !list.popFront(value) && list.size() == 0);
    assert(list.values(true).empty() && list.find(30) == nullptr);
    cout << "All tests passed\n";
}
```

Compared with the singly ring, `popBack`, `erase(node)` and `rotateBackward` are now O(1). `find` and `remove(x)` stay O(n). The price is one more pointer in each node.

A variant adds a [sentinel](02-doubly-linked-list.md), a fake node that is always in the ring, to remove the special cases.

## 6. Where rings are used

- **Round-robin scheduling** ([P3](#p3-round-robin-scheduler-simulation-classic-easy)): each task gets a short turn, in order. "Next task" is one step, and a finished task leaves in O(1).
- **Josephus counting game** ([P4](#p4-josephus-problem-with-a-list-and-with-the-recurrence-classic-medium)): people leave, and the circle closes by itself.

### A media playlist

With "repeat all", the song after the last one is the first one. Keep a pointer `playing` into a circular doubly list. "Next" follows `next`, and "previous" follows `prev`. To remove the current song, remember its `next`, erase the node, and play the remembered one. If it was the only song, set `playing` to `nullptr` instead.

```text
start              [A] B  C      brackets mark the current song
previous            A  B [C]
next               [A] B  C
remove current     [B] C
```

C++ has no circular list type. With `std::list`, when an iterator reaches `end()`, set it to `begin()`.

## 7. Solved problems

### P1. Check Whether a Linked List Is Circular (Classic, Easy)

**Problem:** You get the `head` of a singly linked list. Return `true` if following `next` from `head` comes back to `head`. Here an empty list counts as not circular.

**Example:** `A -> B -> C -> (back to A)` gives `true`. `A -> B -> C -> D -> (back to B)` gives `false`: it has a loop, but the loop does not contain `A`.

**Pattern:** Fast and slow pointers

**How to recognize it:** "Comes back to `head`" asks about a repeat in the walk, and the list may loop without `head`.

**Brute force:** Put visited nodes in a hash set until `nullptr` or a repeat. The list is circular only if the repeated node is `head`. O(n) time on average, O(n) space.

**Key idea:** "Walk until `nullptr` or `head`" hangs on the second example. First run [fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md). If `fast` reaches the end, there is no loop. If they meet, they are inside a loop. Walk that loop once and look for `head`.

**Dry run:** on `A -> B -> C -> D -> B`.

| Step | slow | fast | Meet? |
|---|---|---|---|
| start | A | A | not checked |
| 1 | B | C | no |
| 2 | C | B | no |
| 3 | D | D | yes |

Now walk the loop from `D`: it reads `D`, `B`, `C` and is back at `D`. `A` was not there, so the answer is `false`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int val;
    Node* next;
};

bool isCircular(Node* head) {
    Node* slow = head;
    Node* fast = head;
    while (fast != nullptr && fast->next != nullptr) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {  // inside some loop. Is head part of it?
            Node* node = slow;
            do {
                if (node == head) return true;
                node = node->next;
            } while (node != slow);
            return false;
        }
    }
    return false;  // the list has an end, or it is empty
}

int main() {
    vector<Node> n = {{1, nullptr}, {2, nullptr}, {3, nullptr}, {4, nullptr}};
    for (int i = 0; i < 3; i++) n[i].next = &n[i + 1];
    assert(!isCircular(&n[0]));  // straight list
    n[3].next = &n[0];
    assert(isCircular(&n[0]));   // full ring
    n[3].next = &n[1];
    assert(!isCircular(&n[0]));  // loop that skips head
    assert(isCircular(&n[1]));   // the same loop, entered at a node on it

    Node single{7, nullptr};
    assert(!isCircular(&single));
    single.next = &single;
    assert(isCircular(&single));
    assert(!isCircular(nullptr));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because the pointers meet or reach the end within O(n) steps, plus one lap. O(1) space.

**Follow-up:** "Where does the loop start?" See [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) (LeetCode 142, Medium).

### P2. Split a Circular Linked List Into Two Halves (Classic, Easy)

**Problem:** Split a circular singly linked list into two circular lists, keeping the order. With an odd number of nodes, the first half gets the extra one.

**Example:** the ring `[1,2,3,4,5]` becomes `[1,2,3]` and `[4,5]`.

**Pattern:** Fast and slow pointers

**How to recognize it:** "Halves" needs the middle of a list, so use a fast pointer. "Circular" changes the stop test to `head`.

**Brute force:** Count the nodes in one lap, then walk half of them. It is also O(n) with O(1) space, and a fine answer.

**Key idea:** Move `slow` one step and `fast` two steps while `fast` can do that without reaching `head` again. Then `slow` is the end of the first half. Bring `fast` to the last node, and close both rings.

**Dry run:** on `[1,2,3,4,5]`.

| Step | slow | fast | Can fast jump again? |
|---|---|---|---|
| start | 1 | 1 | yes |
| 1 | 2 | 3 | yes |
| 2 | 3 | 5 | no, `fast->next` is the head |

So `5` points to `4` (the second head), and `3` points back to `1`. With four nodes, `fast` stops at `3`, one before the last node, so it needs one extra step.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int val;
    Node* next;
};

pair<Node*, Node*> splitRing(Node* head) {
    if (head == nullptr || head->next == head) return {head, nullptr};  // nothing to split
    Node* slow = head;
    Node* fast = head;
    while (fast->next != head && fast->next->next != head) {
        slow = slow->next;
        fast = fast->next->next;
    }
    if (fast->next != head) fast = fast->next;  // even length: step to the last node
    Node* second = slow->next;                  // read this before changing slow->next
    fast->next = second;                        // close the second ring
    slow->next = head;                          // close the first ring
    return {head, second};
}

vector<int> lap(Node* head) {  // one lap of values, empty for nullptr
    vector<int> values;
    if (head == nullptr) return values;
    Node* node = head;
    do { values.push_back(node->val); node = node->next; } while (node != head);
    return values;
}

int main() {
    for (int n = 0; n <= 9; n++) {  // every size, including 0, 1 and 2
        vector<Node> nodes(n);
        for (int i = 0; i < n; i++) nodes[i] = {i + 1, &nodes[(i + 1) % n]};
        auto [first, second] = splitRing(n ? &nodes[0] : nullptr);
        vector<int> a = lap(first), b = lap(second);
        assert((int)a.size() == (n + 1) / 2 && (int)b.size() == n / 2);
        a.insert(a.end(), b.begin(), b.end());
        for (int i = 0; i < n; i++) assert(a[i] == i + 1);  // order is kept
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because `fast` goes around at most once. O(1) space, because only pointers change.

**Edge cases:** zero or one node; two nodes, where the loop never runs. [LeetCode 2674](https://leetcode.com/problems/split-a-circular-linked-list/) (Medium, Premium) asks for this split.

### P3. Round-Robin Scheduler Simulation (Classic, Easy)

**Problem:** Process `i` needs `burst[i]` units of processor time. All processes are waiting at time 0, in index order. Each turn, a process runs for at most `quantum` units, then the next one gets its turn. Return the time when each process finishes. `quantum` and every burst are at least 1.

**Example:** `burst = [5,2,4]`, `quantum = 2` gives `[11,4,10]`. P1 needs one turn, so it finishes at time 4.

**Pattern:** Queue simulation

**How to recognize it:** "Each in turn", "time slice", and finished items leave: a ring with deletes at the current position.

**Brute force:** Loop over the array again and again. Skip finished processes. This is O(n * m) time, where m is the most turns of one process.

**Key idea:** Put the processes in a ring. Keep a pointer `before`, the node just before the one that runs. If the running process finishes, unlink it. Otherwise move `before` forward.

**Dry run:** on `[5,2,4]`, quantum 2.

| Turn | Runs | Time used | Work left | Clock | Waiting ring, next first |
|---|---|---|---|---|---|
| 1 | P0 | 2 | 3 | 2 | P1, P2, P0 |
| 2 | P1 | 2 | 0, leaves | 4 | P2, P0 |
| 3 | P2 | 2 | 2 | 6 | P0, P2 |
| 4 | P0 | 2 | 1 | 8 | P2, P0 |
| 5 | P2 | 2 | 0, leaves | 10 | P0 |
| 6 | P0 | 1 | 0, leaves | 11 | empty |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int id;
    int left;  // work that remains
    Node* next;
};

vector<long long> finishTimes(const vector<int>& burst, int quantum) {
    int alive = (int)burst.size();
    vector<long long> finish(alive);
    Node* tail = nullptr;
    for (int i = 0; i < (int)burst.size(); i++) {
        Node* node = new Node{i, burst[i], nullptr};
        if (tail == nullptr) node->next = node;
        else { node->next = tail->next; tail->next = node; }
        tail = node;
    }
    long long clock = 0;    // the total can pass the int limit
    Node* before = tail;    // before->next runs now
    while (alive > 0) {
        Node* running = before->next;
        int used = min(quantum, running->left);
        clock += used;
        running->left -= used;
        if (running->left > 0) {
            before = running;
        } else {
            finish[running->id] = clock;
            before->next = running->next;  // before stays: its next is the new runner
            delete running;
            alive--;
        }
    }
    return finish;
}

int main() {
    using Times = vector<long long>;
    assert((finishTimes({5, 2, 4}, 2) == Times{11, 4, 10}));
    assert(finishTimes({}, 2).empty());
    assert((finishTimes({7}, 3) == Times{7}));               // alone: three turns in a row
    assert((finishTimes({3, 1, 2}, 10) == Times{3, 4, 6}));  // large quantum: first come, first served
    assert((finishTimes({2000000000, 2000000000}, 1000000000) == Times{3000000000LL, 4000000000LL}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + t) time, where t is the number of turns: the sum of all `burst[i] / quantum`, each rounded up. Each turn is O(1). O(n) space for the ring and the result.

**Follow-up:** "What if processes arrive at different times?" Use a [queue](07-queue-from-zero.md): after each turn, add the new arrivals, then the unfinished process. If nobody waits, jump the clock forward.

### P4. Josephus Problem With a List and With the Recurrence (Classic, Medium)

**Problem:** People `1` to `n` sit in a circle. Counting starts at person 1. Every `k`-th person leaves, and counting restarts at the next one. Return the leaving order. Also find the last person without building the circle. `n` and `k` are at least 1.

**Example:** `n = 7`, `k = 3` gives the order `3, 6, 2, 7, 5, 1, 4`. Person `4` is the last one.

**Pattern:** Simulation, Recursion

**How to recognize it:** A circle, a fixed count, and people who leave. If you need **who leaves when**, simulate. If you need only **the winner**, use the recurrence. (A **recurrence** is a rule that builds the answer for n from the answer for a smaller n.)

**Brute force:** Keep the people in a `vector` and `erase` one each round. Each erase shifts elements, so the total is O(n^2).

**Key idea:** There are two tools.

*With the list:* Stand on the node **before** the victim. Start at the last person. Walk `k - 1` steps, then unlink the next node. Walking full laps changes nothing, so walk only `(k - 1) % size` steps.

**Dry run:** the list, with `n = 7`, `k = 3`.

| size | before starts at | Steps | before ends at | Leaves | Ring after, next first |
|---|---|---|---|---|---|
| 7 | 7 | 2 | 2 | 3 | 4 5 6 7 1 2 |
| 6 | 2 | 2 | 5 | 6 | 7 1 2 4 5 |
| 5 | 5 | 2 | 1 | 2 | 4 5 7 1 |
| 4 | 1 | 2 | 5 | 7 | 1 4 5 |
| 3 | 5 | 2 | 4 | 5 | 1 4 |
| 2 | 4 | 0 | 4 | 1 | 4 |

*With the recurrence:* Number the seats from **0**. With `n` people, the first to leave is in seat `(k - 1) % n`. Counting restarts at seat `k % n`. Now `n - 1` people remain. Give them new numbers, starting with 0 at the restart seat. This is the same game with one person fewer.

With `n = 7`, `k = 3`, seat 2 leaves:

| New seat (game of 6) | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Old seat (game of 7) | 3 | 4 | 5 | 6 | 0 | 1 |

So `old = (new + k) % n`. Let `w(n)` be the winning seat. Then `w(1) = 0` and `w(n) = (w(n - 1) + k) % n`.

| size | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| w | 0 | (0+3)%2 = 1 | (1+3)%3 = 1 | (1+3)%4 = 0 | (0+3)%5 = 3 | (3+3)%6 = 0 | (0+3)%7 = 3 |

Seat 3 is person **4**, as in the list simulation.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int person;
    Node* next;
};

vector<int> leavingOrder(int n, int k) {  // the winner is the last entry
    Node* before = new Node{1, nullptr};
    Node* first = before;
    for (int person = 2; person <= n; person++) {
        before->next = new Node{person, nullptr};
        before = before->next;
    }
    before->next = first;  // close the ring. before is now the last person

    vector<int> order;
    for (int size = n; size > 1; size--) {
        for (int step = 0; step < (k - 1) % size; step++) before = before->next;
        Node* victim = before->next;
        order.push_back(victim->person);
        before->next = victim->next;
        delete victim;
    }
    order.push_back(before->person);
    delete before;
    return order;
}

int josephus(int n, int k) {
    int seat = 0;  // the winner of a game with one person
    for (int size = 2; size <= n; size++) {
        seat = (int)((seat + (long long)k) % size);  // long long: k may be huge
    }
    return seat + 1;  // seats start at 0, people start at 1
}

int main() {
    assert((leavingOrder(7, 3) == vector<int>{3, 6, 2, 7, 5, 1, 4}));
    assert((leavingOrder(1, 5) == vector<int>{1}));        // nobody leaves
    assert((leavingOrder(4, 1) == vector<int>{1, 2, 3, 4}));
    assert(josephus(7, 3) == 4 && josephus(1, 5) == 1);
    assert(josephus(3, INT_MAX) == 3);                     // order: 1, 2, then 3 wins
    for (int n = 1; n <= 30; n++)
        for (int k = 1; k <= 40; k++)                      // k larger than n too
            assert(leavingOrder(n, k).back() == josephus(n, k));
    cout << "All tests passed\n";
}
```

**Complexity:** The list takes O(n * min(n, k)) time, because each of the n - 1 rounds walks fewer than `min(size, k)` steps. It uses O(n) space. The recurrence takes O(n) time and O(1) space.

**Follow-up:** "Is there a faster way for `k = 2`?" Yes. Let `p` be the largest power of two that is not above `n`. The winner is `2 * (n - p) + 1`, found in O(log n) time. For `n = 7`, `p = 4` and the winner is 7.

### P5. Find the Winner of the Circular Game ([LeetCode 1823](https://leetcode.com/problems/find-the-winner-of-the-circular-game/), Medium)

**Problem:** Friends `1` to `n` sit in a circle. Starting at friend 1, count `k` friends. The last one counted leaves, and counting restarts at the next friend. Return the winner. Here `1 <= k <= n <= 500`.

**Example:** `n = 5`, `k = 2` gives `3`. The friends leave in the order 2, 4, 1, 5.

**Pattern:** Recursion

**How to recognize it:** "Sitting in a circle", "count `k`" and "leaves" make this the Josephus problem. Only the winner is asked, so you do not need the circle.

**Brute force:** Put the friends in a queue. Move `k - 1` from the front to the back, remove the front, and repeat. O(n * k) time, O(n) space.

**Key idea:** Use `w(1) = 0` and `w(n) = (w(n - 1) + k) % n` from [P4](#p4-josephus-problem-with-a-list-and-with-the-recurrence-classic-medium).

**Dry run:** `n = 5`, `k = 2`. For sizes 1 to 5, `w` is 0, 0, 2, 0, 2. Seat 2 is friend 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findTheWinner(int n, int k) {
        int seat = 0;  // winning seat (from 0) when one friend plays
        for (int size = 2; size <= n; size++) {
            seat = (seat + k) % size;  // seat in the bigger circle
        }
        return seat + 1;
    }
};

int main() {
    Solution solution;
    assert(solution.findTheWinner(5, 2) == 3);
    assert(solution.findTheWinner(6, 5) == 1);
    assert(solution.findTheWinner(1, 1) == 1);
    assert(solution.findTheWinner(8, 1) == 8);  // k = 1: they leave in order
    assert(solution.findTheWinner(4, 4) == 2);  // they leave in the order 4, 1, 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one step for each circle size. O(1) space.

**Follow-up:** "Write it recursively." Return `(w(n - 1, k) + k) % n`, with `w(1, k) = 0`. It uses O(n) stack space.

### P6. Insert into a Sorted Circular Linked List ([LeetCode 708](https://leetcode.com/problems/insert-into-a-sorted-circular-linked-list/), Medium, Premium)

**Problem:** You get any node of a circular list whose values are in non-decreasing order around the ring. Insert `insertVal` so that the order stays. Return the node you were given. If the list is empty, create a one-node ring and return it.

**Example:** the ring read from the given node is `[3,4,1]`, and `insertVal = 2`. The result is `[3,4,1,2]`.

**Pattern:** Linked list manipulation

**How to recognize it:** "Sorted" plus "circular" plus "any node". The smallest value can be anywhere, so you cannot stop at the first bigger value.

**Brute force:** Copy the values, add the new one, sort, and rebuild the ring. O(n log n) time, O(n) space.

**Key idea:** Check each neighbor pair `prev`, `cur` during one lap. There are only three cases.

| Case | Test | Example: insert into 1, 3, 4 |
|---|---|---|
| Normal gap | `prev <= x <= cur` | `x = 2` goes between 1 and 3 |
| The **drop** (`prev > cur`: largest meets smallest) | `x >= prev` or `x <= cur` | `x = 9` or `x = 0` goes between 4 and 1 |
| A full lap finds nothing | all values are equal | insert anywhere |

Why is the last row true? If the values are not all equal, the ring has exactly one drop. An `x` at least as large as the maximum, or at most the minimum, fits at the drop. Any other `x` fits in some gap on the climb from the minimum to the maximum.

**Dry run:** given node 3 in `3 -> 4 -> 1`, insert 2.

| prev | cur | Normal gap? | Drop that fits? | Action |
|---|---|---|---|---|
| 3 | 4 | no | no drop | move on |
| 4 | 1 | no | drop, but 2 is not >= 4 and not <= 1 | move on |
| 1 | 3 | yes, 1 <= 2 <= 3 | | insert here |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Node {
public:
    int val;
    Node* next;
    Node(int value, Node* after = nullptr) : val(value), next(after) {}
};

class Solution {
public:
    Node* insert(Node* head, int insertVal) {
        if (head == nullptr) {
            Node* only = new Node(insertVal);
            only->next = only;
            return only;
        }
        Node* prev = head;
        do {
            Node* cur = prev->next;
            bool inGap = prev->val <= insertVal && insertVal <= cur->val;
            bool atDrop = prev->val > cur->val && (insertVal >= prev->val || insertVal <= cur->val);
            if (inGap || atDrop) break;
            prev = cur;
        } while (prev != head);  // after a full lap, prev is head: any place is right
        prev->next = new Node(insertVal, prev->next);
        return head;
    }
};

// Builds a ring, inserts x, returns one lap, then frees every node.
vector<int> run(const vector<int>& values, int x) {
    vector<Node*> nodes;
    for (int value : values) nodes.push_back(new Node(value));
    int n = (int)nodes.size();
    for (int i = 0; i < n; i++) nodes[i]->next = nodes[(i + 1) % n];
    Node* result = Solution().insert(n > 0 ? nodes[0] : nullptr, x);
    assert(n == 0 || result == nodes[0]);  // the given node is returned
    vector<int> lap;
    nodes.clear();
    Node* node = result;
    do {
        lap.push_back(node->val);
        nodes.push_back(node);
        node = node->next;
    } while (node != result);
    for (Node* used : nodes) delete used;
    return lap;
}

int main() {
    assert((run({3, 4, 1}, 2) == vector<int>{3, 4, 1, 2}));
    assert((run({3, 4, 1}, 5) == vector<int>{3, 4, 5, 1}));     // new maximum
    assert((run({3, 4, 1}, 0) == vector<int>{3, 4, 0, 1}));     // new minimum
    assert((run({}, 1) == vector<int>{1}));
    assert((run({1}, 0) == vector<int>{1, 0}));
    assert((run({3, 3, 3}, 0) == vector<int>{3, 0, 3, 3}));     // all equal: must not loop forever
    assert((run({5, 1, 3, 5}, 5) == vector<int>{5, 5, 1, 3, 5}));  // another copy of the maximum
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for at most one lap. O(1) extra space.

**Follow-up:** "Delete a value instead." Stop after one lap. If you delete the node the caller holds, return another one, or `nullptr` for an empty ring.

## Common pitfalls

1. **`while (node != head)` that starts at `head`.** The body never runs. Use `do-while`, after an empty check.
2. **Forgetting the one-node ring.** `before->next = victim->next` changes nothing there, and `tail` points to deleted memory. If `victim->next == victim`, set the pointer to `nullptr`.
3. **Not moving `tail` or `head`.** If you delete the node it points to, move it to a neighbor first.
4. **A new node that points nowhere.** In an empty list, set `node->next = node` (and `node->prev = node`).
5. **A destructor that walks until it is back at `tail->next`.** The test can read a deleted node. Cut the ring first, then walk to `nullptr`.
6. **Josephus off by one.** In a singly ring, stand **before** the victim: walk `k - 1` steps from the last person. In the formula, seats start at 0, so add 1 at the end. The formula is `% size`, not `% n`.
7. **Sorted ring: looping until you find a place.** With all values equal, no neighbor test may succeed. Stop after one lap and insert there.

## Practice list

- [ ] [Find the Losers of the Circular Game](https://leetcode.com/problems/find-the-losers-of-the-circular-game/) (LeetCode 2682, Easy): jump with modulo until a seat repeats.
- [ ] [Rotate List](https://leetcode.com/problems/rotate-list/) (LeetCode 61, Medium): close the list into a ring, then cut it at the new end.
- [ ] [Find the Student that Will Replace the Chalk](https://leetcode.com/problems/find-the-student-that-will-replace-the-chalk/) (LeetCode 1894, Medium): skip full laps. The lap total needs `long long`.
- [ ] [Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) (LeetCode 622, Medium): a ring with a fixed capacity.
- [ ] [Elimination Game](https://leetcode.com/problems/elimination-game/) (LeetCode 390, Medium): find a recurrence like Josephus for a line of numbers.

## Interview questions

<details>
<summary><strong>Q1. Why keep a pointer to the tail and not to the head?</strong></summary>

The first node is `tail->next`, so one pointer gives both ends. Insert at either end and delete at the front are then O(1). With only `head`, I would walk the whole ring to find the last node.

</details>

<details>
<summary><strong>Q2. How do you traverse a circular list safely?</strong></summary>

I return early if the list is empty. Then a `do-while` loop visits a node, moves to `next`, and stops at the start again. A plain `while` with the same test would stop before the first visit.

</details>

<details>
<summary><strong>Q3. When is a circular list better than a circular array?</strong></summary>

When items leave or join in the middle, at a position I already hold. The list does that in O(1), and an array has to shift elements. If changes happen only at the ends and the size is fixed, the array is better, because it creates no nodes.

</details>

<details>
<summary><strong>Q4. Explain the Josephus formula.</strong></summary>

After one person leaves, the same game remains with one person fewer, and its seat numbers are shifted by k. So if seat w wins the smaller game, seat (w + k) mod n wins the bigger one. I start with seat 0 and loop up to n, in O(n) time and O(1) space.

</details>
