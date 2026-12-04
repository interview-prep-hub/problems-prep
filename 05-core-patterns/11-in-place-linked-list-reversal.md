# In-Place Linked List Reversal

> **Level:** Intermediate · **Priority:** T1 · **Time:** 180 min · **Read first:** [Singly linked list](../03-linked-lists-stacks-queues/01-singly-linked-list.md), [Recursion from zero](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) · **Next:** [Monotonic stack](12-monotonic-stack.md)

This chapter teaches how to turn a linked list, or a part of it, backward by changing only the links between nodes. Interviewers ask it often, because a few lines of code show whether you can handle pointers without losing nodes.

## Quick revision

- A **singly linked list** is a chain of nodes. Each node has a value and a `next` pointer to the following node.
- **In place** means you change the links of the existing nodes. You create no new list and use only a few extra variables.
- Three pointers: `previous` (the reversed part), `current` (the node you are fixing), `following` (the saved rest).
- Four lines, in this order: **save** `following`, **turn** `current->next`, move `previous`, move `current`.
- When the loop ends, `previous` is the new head. Return it, not `head`.
- All the loop versions take O(n) time and O(1) extra space.
- **Recursive reversal:** reverse the rest, then `head->next->next = head` and `head->next = nullptr`. It uses O(n) stack space.
- **Reversing a block** in the middle needs two joins: the node before the block points to the new first node, and the old first node points to the node after the block.
- The old **first** node of a block becomes its **last** node.
- Use a **dummy node** (a fake node before `head`) when the first block may start at `head`. Return `dummy.next`.
- For a block, **count** the turns. Do not run until `nullptr`.
- **Front insertion** is another way: again and again, move the node right after the old first node to the front of the block.
- **Groups:** find the group, check its size, reverse it or skip it, then move `before` to the last node of that group.
- **Swapping pairs** is reversal in groups of 2.
- To compare the front with the back, find the middle and reverse the second half.

## How to recognize it

Ask these four questions. If all four answers are yes, use in-place reversal.

1. Is the input a linked list, or another chain of `next` pointers?
2. Does the result need some stretch of nodes to run in the **opposite direction**?
3. Should you do it by changing links in the same nodes, with no copy of the list? (Words such as "O(1) extra space" or "do not change values" force this.)
4. Can you say where each stretch starts and ends: the whole list, positions, a group size, or the middle?

| Words in the problem | What they tell you |
|---|---|
| "reverse a linked list" | The basic three pointer loop ([P1](#p1-reverse-linked-list-leetcode-206-easy)) |
| "swap every two adjacent nodes" | Groups of size 2 ([P2](#p2-swap-nodes-in-pairs-leetcode-24-medium)) |
| "reverse from position left to position right" | One block with two joins ([P3](#p3-reverse-linked-list-ii-leetcode-92-medium)) |
| "groups of length 1, 2, 3, ...", "reverse the groups that ..." | A group loop that counts, then decides ([P4](#p4-reverse-nodes-in-even-length-groups-leetcode-2074-medium)) |
| "reverse the nodes k at a time", "leftover nodes stay as they are" | Check that k nodes exist before you touch them ([P5](#p5-reverse-nodes-in-k-group-leetcode-25-hard)) |
| "doubly linked list", "reverse in groups of k" | The same group loop. Swap `prev` and `next` inside a group, then set four edge links ([P6](#p6-reverse-a-doubly-linked-list-in-groups-of-k-classic-hard)) |
| "do not modify the values", "only the nodes may be changed" | You must relink. Copying values is not allowed |
| "O(1) extra memory" | No array, stack or recursion. Use the loop |
| "palindrome list", "pair the first node with the last" | Reverse the second half, then walk both halves |
| "digits with the most significant first", and you must add to the number | The carry moves from the tail. Reversing lets you walk that way |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Reverse an array or a string in place | [Two pointers from both ends](01-two-pointers-opposite-ends.md) | You can reach both ends by index and swap them. A singly list cannot walk backward. |
| Find the middle, find a cycle, find the n-th node from the end | [Fast and slow pointers](03-fast-and-slow-pointers.md) | You only need to find a position. No link has to change. |
| Rotate, split, partition or merge lists | [Linked list problems](../03-linked-lists-stacks-queues/04-linked-list-problems.md) and [Singly linked list](../03-linked-lists-stacks-queues/01-singly-linked-list.md) | You cut and join pieces, but nodes inside a piece keep their direction. |
| "Sort the list" | [Linked list problems](../03-linked-lists-stacks-queues/04-linked-list-problems.md) | The new order depends on the values. Reversal depends only on positions. |
| "The next greater value for each node" | [Monotonic stack](12-monotonic-stack.md) | You must remember the values that still wait for an answer. |
| "Print the values backward, but do not change the list" | [Recursion](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) or a [stack](../03-linked-lists-stacks-queues/05-stack-from-zero.md) | Reversal changes the links. Both of these only read them, at the cost of extra memory. |
| You must step backward many times, between many operations | [Doubly linked list](../03-linked-lists-stacks-queues/02-doubly-linked-list.md) | Each node stores both directions all the time. |

## 1. The idea in plain English

Think of friends spread around a park. Each friend holds a note with the name of the next friend. To reverse the chain, nobody moves. Each friend crosses out the name on the note and writes the name of the friend **before** them.

There is one danger. When you cross out a name, you forget where to go next. So you copy that name down first.

A linked list works the same way:

```text
Before:   head -> 1 -> 2 -> 3 -> null

After:    null <- 1 <- 2 <- 3 <- head
```

The three nodes stay where they are in memory. Only their `next` pointers change, and `head` moves to the node that used to be last.

The **head** is the pointer to the first node. The **tail** is the last node. `null` (written `nullptr` in C++) means "no node".

Here is the node type that LeetCode uses:

```text
struct ListNode {
    int val;          the value stored in this node
    ListNode* next;   address of the following node, or nullptr at the end
};
```

## 2. Three pointers, drawn step by step

You need three pointers:

| Pointer | Meaning |
|---|---|
| `previous` | The head of the part you have already reversed. It starts as `nullptr`. |
| `current` | The node whose link you are about to turn. It starts at `head`. |
| `following` | The node after `current`. You save it so that you do not lose the rest. |

Each round of the loop runs four lines:

```cpp snippet
ListNode* following = current->next;  // save it: the next line destroys this link
current->next = previous;             // turn the arrow
previous = current;
current = following;
```

Watch the first round on `1 -> 2 -> 3`. In the pictures, `p` is `previous`, `c` is `current` and `f` is `following`.

```text
Start               null      1 -> 2 -> 3 -> null
                     p        c

Line 1: save        null      1 -> 2 -> 3 -> null
                     p        c    f

Line 2: turn        null <--- 1    2 -> 3 -> null
                     p        c    f

Lines 3, 4: move    null <--- 1    2 -> 3 -> null
                              p    c
```

Rounds 2 and 3 do the same thing:

```text
After round 2       null <- 1 <- 2    3 -> null
                                 p    c

After round 3       null <- 1 <- 2 <- 3    null
                                      p     c

c is null, so the loop stops. p is the new head: 3 -> 2 -> 1 -> null
```

### Why it works

Before every round, two facts are true:

- `previous` heads a list of the nodes you have visited, **in reverse order**.
- `current` heads a list of the nodes you have not visited, **in the old order**.

One round takes the front node of the second list and puts it on the front of the first list. Both facts stay true. It is like moving cards one by one from the top of one pile to the top of another: the order flips. When `current` is `nullptr`, every node is in the first list.

### Why the order of the four lines matters

| Mistake | What goes wrong |
|---|---|
| Turn the arrow before saving `following` | The only link to the rest of the list is gone. |
| Move `current` before `previous` | `previous` becomes the new `current`. In the next round, that node points to itself. |
| Return `current` | It is always `nullptr` when the loop ends. |

## 3. Reversing with recursion

**Recursion** means a function calls itself on a smaller input. Here the smaller input is the list without its first node.

Trust the call to do its job: `reverseListRecursive(head->next)` reverses the rest and returns the new head. After it returns, only one node is out of place: `head`.

On `1 -> 2 -> 3 -> 4`, this is the picture when the call for the rest has just returned to node 1:

```text
 head                       newHead
  |                            |
  v                            v
  1 -----> 2 <----- 3 <------- 4
           |
           v
          null
```

Node 1 still points to node 2. Node 2 is now the **last** node of the reversed rest. So two lines finish the job:

```cpp snippet
head->next->next = head;  // head->next is now the last node of the reversed rest
head->next = nullptr;     // head is the new last node
```

The first line makes 2 point back to 1. For a moment, 1 and 2 point at each other. The second line removes the old link from 1.

The calls finish from the back of the list to the front:

| Call that returns | `head` | Links written | List that `newHead` starts |
|---|---|---|---|
| for node 4 | 4 | none (base case) | `4` |
| for node 3 | 3 | 4 -> 3, 3 -> null | `4 -> 3` |
| for node 2 | 2 | 3 -> 2, 2 -> null | `4 -> 3 -> 2` |
| for node 1 | 1 | 2 -> 1, 1 -> null | `4 -> 3 -> 2 -> 1` |

The **base case** (the input that needs no more calls) is an empty list or a single node. Both are already reversed.

| | Loop | Recursion |
|---|---|---|
| Time | O(n) | O(n) |
| Extra space | O(1) | O(n), because n calls wait on the call stack |
| Risk | Losing a link | Also stack overflow (a crash when too many calls wait) on a very long list |

In an interview, write the loop unless you are asked for recursion. Be ready to write both.

## 4. Reversing a block and joining both ends

A **block** is a run of neighboring nodes. Often you must reverse only one block and keep the rest. The reversal is the same loop. The new work is joining the ends.

Reverse positions 2 to 4 of this list. (Position 1 is the first node.) Three nodes get a name:

```text
    1    ->    2    ->    3    ->    4    ->    5
  before     first                            after
             \________ the block ________/
```

**Step 1.** Run the loop exactly 3 times, once for each node in the block. Start with `previous = nullptr` and `current = first`. The list is now in pieces:

```text
  1 -> 2 -> null          4 -> 3 -> 2          5
before first           previous              current
```

Node 2 appears twice in this picture. It is one node: `before` still points to it, and it points to `null`.

**Step 2.** Make the two joins:

```text
before->next = previous     1 -> 4 -> 3 -> 2 -> null
first->next  = current      1 -> 4 -> 3 -> 2 -> 5
```

You will use this again, so put it in a helper:

```cpp snippet
// Reverses the `count` nodes after `before`. Needs count >= 1 and at least `count` nodes there.
// Returns the new last node of the block.
ListNode* reverseAfter(ListNode* before, int count) {
    ListNode* first = before->next;  // it will become the last node of the block
    ListNode* previous = nullptr;
    ListNode* current = first;
    for (int i = 0; i < count; i++) {
        ListNode* following = current->next;
        current->next = previous;
        previous = current;
        current = following;
    }
    before->next = previous;  // join 1: front part to the new first node
    first->next = current;    // join 2: new last node to the back part
    return first;
}
```

### The checklist for safe joins

| Name | Points at | After the reversal | If you forget it |
|---|---|---|---|
| `before` | The node just before the block | Its `next` is the old last node of the block | The front part still points at the old first node, so most of the block is skipped |
| `first` | The old first node | Its `next` is `after`. It is now last | The list ends at the block, and the back part is lost |
| `previous` | The old last node, when the loop ends | It is the new first node | You cannot make join 1 |
| `current` | The node `after`, when the loop ends | It does not change | You cannot make join 2 |

**What if the block starts at `head`?** Then there is no node before it. A **dummy node** solves this. It is a fake node that you put before `head`, so every real node has a node before it.

```text
dummy -> 1 -> 2 -> 3
before   first
```

At the end, return `dummy.next`. It is correct whether the head changed or not.

**A shortcut for join 2.** If you already know `after`, start with `previous = after` in place of `nullptr`. The first arrow you turn then points at the back part, so join 2 happens by itself. [P5](#p5-reverse-nodes-in-k-group-leetcode-25-hard) does this.

## 5. Front insertion: another way to reverse a block

Here you do not turn arrows one by one. You keep `before` and `first` fixed. Again and again, you take the node right after `first` and move it to the front of the block.

```text
start             1 -> 2 -> 3 -> 4 -> 5      before = 1, first = 2
move 3 to front   1 -> 3 -> 2 -> 4 -> 5
move 4 to front   1 -> 4 -> 3 -> 2 -> 5      done
```

A block of 3 nodes needs 2 moves. Each move changes three links:

```cpp snippet
ListNode* moving = first->next;
first->next = moving->next;   // take moving out of the list
moving->next = before->next;  // point it at the current front of the block
before->next = moving;        // it is the new front
```

`first` never moves in your code, but it slides toward the back of the block.

| | Turn and join (section 4) | Front insertion |
|---|---|---|
| Is the list one whole chain between rounds? | No, only after the two joins | Yes, after every complete move |
| Extra joins at the end | Two | None |
| What you need to remember | The loop from section 2, plus the joins | A new move of three links |

Both are O(n) time and O(1) space. Learn one very well. Turn and join is a good first choice, because it reuses the loop you already know.

## 6. Groups: a loop around the block

Group problems repeat the block reversal along the list. Here are groups of 2 on five nodes. `B` marks `before`, the node just before the next group.

```text
dummy -> 1 -> 2 -> 3 -> 4 -> 5
  B

dummy -> 2 -> 1 -> 3 -> 4 -> 5
              B

dummy -> 2 -> 1 -> 4 -> 3 -> 5
                        B

Only one node is left after B. It is not a full group, so stop.
```

Notice where `B` goes: to the **last** node of the group you just finished.

Every group loop has the same shape:

```text
before = dummy
while a node exists after before:
    1. walk forward from before to find the group, and count its nodes
    2. decide: reverse it, skip it, or stop
    3. set before to the last node of this group
return dummy.next
```

Read the problem for the answers to three questions:

| Question | Swap pairs (P2) | Even length groups (P4) | k-group (P5) |
|---|---|---|---|
| How big is the next group? | 2 | 1, then 2, then 3, ... | k |
| What if too few nodes remain? | Leave them | They form a shorter group | Leave them |
| Which groups do you reverse? | Every full group | Groups with an even real size | Every full group |

## 7. Reversal as one step of a bigger problem

Sometimes the problem never says "reverse". You choose to reverse because a singly list only walks forward.

| Need | Recipe | Tiny example | Where it is solved |
|---|---|---|---|
| Compare or mix the front and the back | Find the middle, reverse the second half, walk both halves | `1 -> 2 -> 2 -> 1` gives halves `1 -> 2` and `1 -> 2`, so it is a palindrome | [Fast and slow pointers](03-fast-and-slow-pointers.md) |
| Work from the last node to the first, such as adding a carry | Reverse, do the work, reverse back | Add 1 to `1 -> 2 -> 9`: reverse to `9 -> 2 -> 1`, add to get `0 -> 3 -> 1`, reverse to `1 -> 3 -> 0`. A carry left after the last node needs a new node | Related carry problems are on [Linked list problems](../03-linked-lists-stacks-queues/04-linked-list-problems.md) |

If the caller still needs the original list, reverse the changed part again before you return.

## 8. Solved problems

P1 to P5 use the LeetCode node type. `buildList` makes a list for a test. `readAndFree` returns the values and frees the nodes. To submit on LeetCode, paste only the `Solution` class. P6 is not on LeetCode, so it defines its own node type.

### P1. Reverse Linked List ([LeetCode 206](https://leetcode.com/problems/reverse-linked-list/), Easy)

**Problem:** You get the head of a singly linked list with 0 to 5000 nodes. Reverse the list and return the new head.

**Example:** `1 -> 2 -> 3 -> 4` gives `4 -> 3 -> 2 -> 1`, because every link turns around.

**Pattern:** In-place linked list reversal

**How to recognize it:** The task is the pattern itself: the same nodes, with every link pointing the other way. The follow-up on LeetCode asks for both a loop and recursion.

**Brute force:** Copy the values into an array and write them back from the end. That is O(n) time and O(n) space. It changes values and leaves the links alone, so it does not show the skill being tested.

**Key idea:** Visit each node once and point it at the node before it. Save the next node first.

**Dry run:** on `1 -> 2 -> 3 -> 4`.

| Round | current | following | Link written | previous after | current after | Reversed part | Rest |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 1 -> null | 1 | 2 | `1` | `2 -> 3 -> 4` |
| 2 | 2 | 3 | 2 -> 1 | 2 | 3 | `2 -> 1` | `3 -> 4` |
| 3 | 3 | 4 | 3 -> 2 | 3 | 4 | `3 -> 2 -> 1` | `4` |
| 4 | 4 | null | 4 -> 3 | 4 | null | `4 -> 3 -> 2 -> 1` | empty |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* rest = nullptr) : val(x), next(rest) {}
};

class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        ListNode* previous = nullptr;  // head of the part already reversed
        ListNode* current = head;      // head of the part not yet visited
        while (current != nullptr) {
            ListNode* following = current->next;  // save it: the next line destroys this link
            current->next = previous;             // turn the arrow
            previous = current;
            current = following;
        }
        return previous;  // current is null here, so previous is the old last node
    }

    ListNode* reverseListRecursive(ListNode* head) {
        if (head == nullptr || head->next == nullptr) return head;  // already reversed
        ListNode* newHead = reverseListRecursive(head->next);
        head->next->next = head;  // head->next is now the last node of the reversed rest
        head->next = nullptr;     // head is the new last node
        return newHead;
    }
};

ListNode* buildList(const vector<int>& values) {
    ListNode* head = nullptr;
    for (int i = (int)values.size() - 1; i >= 0; i--) head = new ListNode(values[i], head);
    return head;
}

vector<int> readAndFree(ListNode* head) {
    vector<int> values;
    while (head != nullptr) {
        ListNode* following = head->next;
        values.push_back(head->val);
        delete head;
        head = following;
    }
    return values;
}

int main() {
    Solution solution;
    assert((readAndFree(solution.reverseList(buildList({1, 2, 3, 4}))) == vector<int>{4, 3, 2, 1}));
    assert((readAndFree(solution.reverseListRecursive(buildList({1, 2, 3, 4}))) == vector<int>{4, 3, 2, 1}));
    assert(solution.reverseList(nullptr) == nullptr);  // empty list
    assert(solution.reverseListRecursive(nullptr) == nullptr);
    assert((readAndFree(solution.reverseList(buildList({7}))) == vector<int>{7}));
    // Two nodes: a forgotten nullptr would leave a loop between them.
    assert((readAndFree(solution.reverseList(buildList({1, 2}))) == vector<int>{2, 1}));
    assert((readAndFree(solution.reverseListRecursive(buildList({1, 2}))) == vector<int>{2, 1}));

    // The same node objects come back, linked in the other order.
    ListNode* first = buildList({1, 2, 3});
    ListNode* second = first->next;
    ListNode* third = second->next;
    ListNode* result = solution.reverseList(first);
    assert(result == third && third->next == second);
    assert(second->next == first && first->next == nullptr);
    readAndFree(result);
    cout << "All tests passed\n";
}
```

**Complexity:** The loop takes O(n) time, because it visits each node once, and O(1) space, because it uses three pointers. The recursion takes O(n) time and O(n) stack space, because up to n calls are on the stack at once.

**Edge cases:** an empty list; one node; two nodes.

**Follow-up:** "How do you reverse a doubly linked list?" Visit each node and swap its `prev` and `next` pointers. After the swap, the old next node is in `prev`, so step there. The last node you visit is the new head.

### P2. Swap Nodes in Pairs ([LeetCode 24](https://leetcode.com/problems/swap-nodes-in-pairs/), Medium)

**Problem:** Swap every two neighboring nodes of a list and return the head. You may not change any value. A last node without a partner stays where it is. The list has 0 to 100 nodes.

**Example:** `1 -> 2 -> 3 -> 4 -> 5` gives `2 -> 1 -> 4 -> 3 -> 5`. Node 5 has no partner.

**Pattern:** In-place linked list reversal

**How to recognize it:** "Every two adjacent nodes" means groups of size 2, and each group is reversed. "Without modifying the values" forces you to relink.

**Brute force:** Put the node pointers in an array, swap neighbors in the array and link the nodes again. O(n) time, but O(n) extra space.

**Key idea:** For one pair, exactly three links change. A dummy node means that the first pair also has a node before it.

```text
before -> first -> second -> rest

1. first->next  = second->next     first now points at the rest
2. second->next = first            second now stands in front
3. before->next = second           the front part now leads to second

before -> second -> first -> rest
```

**Dry run:** on `1 -> 2 -> 3 -> 4 -> 5`.

| Round | before | first | second | List after the round | New before |
|---|---|---|---|---|---|
| 1 | dummy | 1 | 2 | `2 1 3 4 5` | 1 |
| 2 | 1 | 3 | 4 | `2 1 4 3 5` | 3 |
| stop | 3 | 5 | none | `2 1 4 3 5` | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* rest = nullptr) : val(x), next(rest) {}
};

class Solution {
public:
    ListNode* swapPairs(ListNode* head) {
        ListNode dummy(0, head);
        ListNode* before = &dummy;  // the node just before the next pair
        while (before->next != nullptr && before->next->next != nullptr) {
            ListNode* first = before->next;
            ListNode* second = first->next;
            first->next = second->next;  // do this first, while second still knows the rest
            second->next = first;
            before->next = second;
            before = first;  // first is now the back of the pair
        }
        return dummy.next;
    }

    ListNode* swapPairsRecursive(ListNode* head) {
        if (head == nullptr || head->next == nullptr) return head;  // no full pair
        ListNode* second = head->next;
        head->next = swapPairsRecursive(second->next);  // head will be behind second
        second->next = head;
        return second;
    }
};

ListNode* buildList(const vector<int>& values) {
    ListNode* head = nullptr;
    for (int i = (int)values.size() - 1; i >= 0; i--) head = new ListNode(values[i], head);
    return head;
}

vector<int> readAndFree(ListNode* head) {
    vector<int> values;
    while (head != nullptr) {
        ListNode* following = head->next;
        values.push_back(head->val);
        delete head;
        head = following;
    }
    return values;
}

int main() {
    Solution solution;
    assert((readAndFree(solution.swapPairs(buildList({1, 2, 3, 4, 5}))) == vector<int>{2, 1, 4, 3, 5}));
    assert((readAndFree(solution.swapPairsRecursive(buildList({1, 2, 3, 4, 5}))) == vector<int>{2, 1, 4, 3, 5}));
    assert(solution.swapPairs(nullptr) == nullptr);  // empty list
    assert((readAndFree(solution.swapPairs(buildList({1}))) == vector<int>{1}));
    assert((readAndFree(solution.swapPairs(buildList({1, 2}))) == vector<int>{2, 1}));
    assert((readAndFree(solution.swapPairsRecursive(buildList({1, 2, 3}))) == vector<int>{2, 1, 3}));

    // The nodes must move, not the values.
    ListNode* first = buildList({1, 2});
    ListNode* second = first->next;
    ListNode* result = solution.swapPairs(first);
    assert(result == second && second->next == first);
    assert(first->val == 1 && second->val == 2);
    readAndFree(result);
    cout << "All tests passed\n";
}
```

**Complexity:** The loop takes O(n) time, one round for each pair, and O(1) space. The recursive version takes O(n) time and O(n) stack space, because about n / 2 calls are on the stack at once.

**Edge cases:** an empty list; one node; an odd number of nodes.

**Follow-up:** "Why not just swap the two values?" The problem forbids it. In real code a node may hold a large record, and other code may keep a pointer to a node and expect its content to stay.

### P3. Reverse Linked List II ([LeetCode 92](https://leetcode.com/problems/reverse-linked-list-ii/), Medium)

**Problem:** Reverse the nodes from position `left` to position `right`, and return the head. Positions start at 1. The list has n nodes, with 1 <= n <= 500 and 1 <= left <= right <= n.

**Example:** `1 -> 2 -> 3 -> 4 -> 5` with `left = 2` and `right = 4` gives `1 -> 4 -> 3 -> 2 -> 5`.

**Pattern:** In-place linked list reversal

**How to recognize it:** "From position left to position right" is one block with known ends. The LeetCode follow-up asks for one pass.

**Brute force:** Copy the values to an array, reverse that slice and write the values back. O(n) time and O(n) space, and it changes values.

**Key idea:** Walk `left - 1` steps from a dummy node to reach `before`. Reverse exactly `right - left + 1` nodes. Then make the two joins from [section 4](#4-reversing-a-block-and-joining-both-ends).

**Dry run:** on the example. One step from the dummy gives `before = 1`, so `first = 2`.

| Turn | current | following | Link written | previous after | current after |
|---|---|---|---|---|---|
| 1 | 2 | 3 | 2 -> null | 2 | 3 |
| 2 | 3 | 4 | 3 -> 2 | 3 | 4 |
| 3 | 4 | 5 | 4 -> 3 | 4 | 5 |

Join 1 sets `1 -> 4`. Join 2 sets `2 -> 5`. The list is `1 -> 4 -> 3 -> 2 -> 5`.

The program has both methods. `reverseBetween` turns and joins. `reverseBetweenByMoving` uses front insertion.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* rest = nullptr) : val(x), next(rest) {}
};

class Solution {
public:
    ListNode* reverseBetween(ListNode* head, int left, int right) {
        ListNode dummy(0, head);
        ListNode* before = &dummy;
        for (int i = 1; i < left; i++) before = before->next;  // stops just before position left

        ListNode* first = before->next;  // it will become the last node of the block
        ListNode* previous = nullptr;
        ListNode* current = first;
        for (int i = left; i <= right; i++) {  // count the nodes: do not run to nullptr
            ListNode* following = current->next;
            current->next = previous;
            previous = current;
            current = following;
        }
        before->next = previous;  // join 1: front part to the new first node
        first->next = current;    // join 2: new last node to the back part
        return dummy.next;
    }

    ListNode* reverseBetweenByMoving(ListNode* head, int left, int right) {
        ListNode dummy(0, head);
        ListNode* before = &dummy;
        for (int i = 1; i < left; i++) before = before->next;

        ListNode* first = before->next;  // this variable never changes
        for (int i = left; i < right; i++) {  // one move fewer than the block size
            ListNode* moving = first->next;
            first->next = moving->next;   // take moving out of the list
            moving->next = before->next;  // point it at the current front of the block
            before->next = moving;        // it is the new front
        }
        return dummy.next;
    }
};

ListNode* buildList(const vector<int>& values) {
    ListNode* head = nullptr;
    for (int i = (int)values.size() - 1; i >= 0; i--) head = new ListNode(values[i], head);
    return head;
}

vector<int> readAndFree(ListNode* head) {
    vector<int> values;
    while (head != nullptr) {
        ListNode* following = head->next;
        values.push_back(head->val);
        delete head;
        head = following;
    }
    return values;
}

int main() {
    Solution solution;
    assert((readAndFree(solution.reverseBetween(buildList({1, 2, 3, 4, 5}), 2, 4)) == vector<int>{1, 4, 3, 2, 5}));
    assert((readAndFree(solution.reverseBetween(buildList({5}), 1, 1)) == vector<int>{5}));
    assert((readAndFree(solution.reverseBetween(buildList({3, 5}), 1, 2)) == vector<int>{5, 3}));
    // The block starts at head, so the head changes.
    assert((readAndFree(solution.reverseBetween(buildList({1, 2, 3, 4, 5}), 1, 3)) == vector<int>{3, 2, 1, 4, 5}));
    // The block ends at the last node, so the node after it is nullptr.
    assert((readAndFree(solution.reverseBetween(buildList({1, 2, 3, 4, 5}), 3, 5)) == vector<int>{1, 2, 5, 4, 3}));

    // Every possible block of every list with 1 to 7 nodes, for both methods.
    for (int n = 1; n <= 7; n++) {
        vector<int> values(n);
        iota(values.begin(), values.end(), 1);
        for (int left = 1; left <= n; left++) {
            for (int right = left; right <= n; right++) {
                vector<int> expected = values;
                reverse(expected.begin() + left - 1, expected.begin() + right);
                assert(readAndFree(solution.reverseBetween(buildList(values), left, right)) == expected);
                assert(readAndFree(solution.reverseBetweenByMoving(buildList(values), left, right)) == expected);
            }
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because both methods walk forward once and stop at position `right`. O(1) space.

**Edge cases:** `left = 1` (the head changes); `right = n` (nothing after the block); `left = right` (nothing changes).

**Follow-up:** "What if `right` can be larger than the length?" In `reverseBetween`, add `current != nullptr` to the loop condition of the reversal. The block then ends at the last node. If `left` can also be past the end, add `before->next != nullptr` to the first walk. After that walk, return the list unchanged if `before->next` is `nullptr`. Without this check, `first->next` would crash.

### P4. Reverse Nodes in Even Length Groups ([LeetCode 2074](https://leetcode.com/problems/reverse-nodes-in-even-length-groups/), Medium)

**Problem:** Cut the list into groups of planned sizes 1, 2, 3, 4 and so on. The last group may get fewer nodes than planned. Reverse every group whose **real** size is even, and return the head. The list has 1 to 100,000 nodes.

**Example:** `1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8` gives `1 -> 3 -> 2 -> 4 -> 5 -> 6 -> 8 -> 7`.

```text
groups     [1]     [2 3]     [4 5 6]     [7 8]      planned 4, real size 2
size        1        2          3          2
action     keep    reverse     keep      reverse
```

With a ninth node, the last group is `[7 8 9]`. Its real size is 3, so it stays.

**Pattern:** In-place linked list reversal

**How to recognize it:** The list is cut into groups, and some groups are reversed. The group size changes, and the decision depends on how many nodes the group really has. So you must count before you act.

**Brute force:** Copy the values to an array, reverse the right slices and write them back. O(n) time, but O(n) extra space.

**Key idea:** For each group, walk forward at most `planned` steps and count. If the count is even, call the `reverseAfter` helper. In both cases, move `before` to the last node of the group.

**Dry run:** on the example.

| planned | before | Group found | Real size | Reverse? | List after | New before |
|---|---|---|---|---|---|---|
| 1 | dummy | 1 | 1 | no | `1 2 3 4 5 6 7 8` | 1 |
| 2 | 1 | 2, 3 | 2 | yes | `1 3 2 4 5 6 7 8` | 2 |
| 3 | 2 | 4, 5, 6 | 3 | no | `1 3 2 4 5 6 7 8` | 6 |
| 4 | 6 | 7, 8 | 2 | yes | `1 3 2 4 5 6 8 7` | 7 |

No node exists after 7, so the loop ends.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* rest = nullptr) : val(x), next(rest) {}
};

class Solution {
public:
    ListNode* reverseEvenLengthGroups(ListNode* head) {
        ListNode dummy(0, head);
        ListNode* before = &dummy;  // the node just before the next group
        for (int planned = 1; before->next != nullptr; planned++) {
            ListNode* last = before;
            int count = 0;
            while (count < planned && last->next != nullptr) {  // the last group may be short
                last = last->next;
                count++;
            }
            if (count % 2 == 0) last = reverseAfter(before, count);  // the last node changes
            before = last;
        }
        return dummy.next;
    }

private:
    // Reverses the `count` nodes after `before`. Needs count >= 1 and at least `count` nodes there.
    // Returns the new last node of the block.
    ListNode* reverseAfter(ListNode* before, int count) {
        ListNode* first = before->next;  // it will become the last node of the block
        ListNode* previous = nullptr;
        ListNode* current = first;
        for (int i = 0; i < count; i++) {
            ListNode* following = current->next;
            current->next = previous;
            previous = current;
            current = following;
        }
        before->next = previous;  // join 1: front part to the new first node
        first->next = current;    // join 2: new last node to the back part
        return first;
    }
};

ListNode* buildList(const vector<int>& values) {
    ListNode* head = nullptr;
    for (int i = (int)values.size() - 1; i >= 0; i--) head = new ListNode(values[i], head);
    return head;
}

vector<int> readAndFree(ListNode* head) {
    vector<int> values;
    while (head != nullptr) {
        ListNode* following = head->next;
        values.push_back(head->val);
        delete head;
        head = following;
    }
    return values;
}

vector<int> run(const vector<int>& values) {
    Solution solution;
    return readAndFree(solution.reverseEvenLengthGroups(buildList(values)));
}

int main() {
    assert((run({1, 2, 3, 4, 5, 6, 7, 8}) == vector<int>{1, 3, 2, 4, 5, 6, 8, 7}));
    assert((run({1, 2, 3, 4, 5, 6, 7, 8, 9}) == vector<int>{1, 3, 2, 4, 5, 6, 7, 8, 9}));
    assert((run({8}) == vector<int>{8}));
    assert((run({1, 2}) == vector<int>{1, 2}));  // planned 2, real size 1: no reversal
    assert((run({5, 2, 6, 3, 9, 1, 7, 3, 8, 4}) == vector<int>{5, 6, 2, 3, 9, 1, 4, 8, 3, 7}));

    // Compare with the same rule applied to an array.
    for (int n = 1; n <= 60; n++) {
        vector<int> values(n);
        iota(values.begin(), values.end(), 0);
        vector<int> expected = values;
        for (int start = 0, planned = 1; start < n; start += planned, planned++) {
            int size = min(planned, n - start);
            if (size % 2 == 0) reverse(expected.begin() + start, expected.begin() + start + size);
        }
        assert(run(values) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. Each node is walked once while counting, and at most once more while being reversed. O(1) space.

**Edge cases:** one node; a short last group whose real size is even although the planned size is odd, and the opposite.

**Follow-up:** "Reverse the odd-sized groups instead." Change the test to `count % 2 == 1`. A group of size 1 looks the same after reversal, so nothing else changes.

### P5. Reverse Nodes in k-Group ([LeetCode 25](https://leetcode.com/problems/reverse-nodes-in-k-group/), Hard)

**Problem:** Reverse the nodes of a list `k` at a time, and return the head. If fewer than `k` nodes are left at the end, leave them in their old order. Do not change values. The list has n nodes, with 1 <= k <= n <= 5000.

**Example:** `1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8` with `k = 3` gives `3 -> 2 -> 1 -> 6 -> 5 -> 4 -> 7 -> 8`. Nodes 7 and 8 are not a full group.

**Pattern:** In-place linked list reversal

**How to recognize it:** "k at a time" is a group loop. "Left-over nodes remain as they are" means you must know that k nodes exist **before** you turn any arrow. The follow-up asks for O(1) extra memory, which rules out a stack of k nodes and deep recursion.

**Brute force:** Push k nodes onto a stack and pop them to link them in reverse order. O(n) time, but O(k) extra space.

**Key idea:** From `before`, walk k steps to find the k-th node. If it does not exist, stop. Otherwise remember `after = kth->next`, and start the reversal with `previous = after`, so that the back join is automatic.

**Dry run:** on the example, round 1. Here `before = dummy`, `kth = 3` and `after = 4`.

| Turn | current | following | Link written | previous after | current after |
|---|---|---|---|---|---|
| start | | | | 4 | 1 |
| 1 | 1 | 2 | 1 -> 4 | 1 | 2 |
| 2 | 2 | 3 | 2 -> 1 | 2 | 3 |
| 3 | 3 | 4 | 3 -> 2 | 3 | 4 (this is `after`) |

Now `before->next = kth` makes the dummy point at 3. The next round starts after node 1.

| Round | before | kth | after | List after the round |
|---|---|---|---|---|
| 1 | dummy | 3 | 4 | `3 2 1 4 5 6 7 8` |
| 2 | 1 | 6 | 7 | `3 2 1 6 5 4 7 8` |
| 3 | 4 | does not exist | | `3 2 1 6 5 4 7 8` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* rest = nullptr) : val(x), next(rest) {}
};

class Solution {
public:
    ListNode* reverseKGroup(ListNode* head, int k) {
        ListNode dummy(0, head);
        ListNode* before = &dummy;  // the node just before the next group
        while (true) {
            ListNode* kth = before;
            for (int i = 0; i < k && kth != nullptr; i++) kth = kth->next;
            if (kth == nullptr) break;  // fewer than k nodes are left: do not touch them

            ListNode* first = before->next;
            ListNode* after = kth->next;
            ListNode* previous = after;  // so the first arrow we turn already joins the back part
            ListNode* current = first;
            while (current != after) {
                ListNode* following = current->next;
                current->next = previous;
                previous = current;
                current = following;
            }
            before->next = kth;  // kth is the new first node of this group
            before = first;      // first is the new last node: the next group starts after it
        }
        return dummy.next;
    }
};

ListNode* buildList(const vector<int>& values) {
    ListNode* head = nullptr;
    for (int i = (int)values.size() - 1; i >= 0; i--) head = new ListNode(values[i], head);
    return head;
}

vector<int> readAndFree(ListNode* head) {
    vector<int> values;
    while (head != nullptr) {
        ListNode* following = head->next;
        values.push_back(head->val);
        delete head;
        head = following;
    }
    return values;
}

vector<int> run(const vector<int>& values, int k) {
    Solution solution;
    return readAndFree(solution.reverseKGroup(buildList(values), k));
}

int main() {
    assert((run({1, 2, 3, 4, 5, 6, 7, 8}, 3) == vector<int>{3, 2, 1, 6, 5, 4, 7, 8}));
    assert((run({1, 2, 3, 4, 5}, 2) == vector<int>{2, 1, 4, 3, 5}));
    assert((run({1, 2, 3, 4, 5}, 1) == vector<int>{1, 2, 3, 4, 5}));  // nothing moves
    assert((run({1, 2, 3, 4}, 4) == vector<int>{4, 3, 2, 1}));        // one group is the whole list
    assert((run({9}, 1) == vector<int>{9}));

    // Every k for every list with 1 to 9 nodes.
    for (int n = 1; n <= 9; n++) {
        vector<int> values(n);
        iota(values.begin(), values.end(), 1);
        for (int k = 1; k <= n; k++) {
            vector<int> expected = values;
            for (int start = 0; start + k <= n; start += k) {
                reverse(expected.begin() + start, expected.begin() + start + k);
            }
            assert(run(values, k) == expected);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. Each node in a full group is walked once to find `kth` and turned once. The last search fails, and it walks over the leftover nodes (fewer than k) only once. O(1) space.

**Edge cases:** `k = 1`; `k = n`; n divisible by k (the last search finds nothing).

**Follow-up:** "Also reverse the short group at the end." Count how many nodes the search really finds, as in P4. If the count is above 0, reverse that many with `reverseAfter`. Another one: "Reverse one group, skip the next one." After each reversal, walk `before` forward up to k more steps, and stop if the list ends on the way.

### P6. Reverse a doubly linked list in groups of k (Classic, Hard)

**Problem:** In a doubly linked list, `next` points to the following node and `prev` to the one before. Reverse the nodes `k` at a time and return the new head. A last group with fewer than `k` nodes keeps its order. Do not change values, and use O(1) extra space. The list has n nodes, with 0 <= n <= 100,000 and 1 <= k <= 1,000,000,000. In the result, the head's `prev` and the tail's `next` are `nullptr`.

**Example:** `1 <-> 2 <-> 3 <-> 4 <-> 5 <-> 6 <-> 7` with `k = 3` gives `3 <-> 2 <-> 1 <-> 6 <-> 5 <-> 4 <-> 7`. Node 7 alone is not a full group.

**Pattern:** In-place linked list reversal

**How to recognize it:** "Groups of k" calls for the group loop of [section 6](#6-groups-a-loop-around-the-block). "A short last group keeps its order" means you find the k-th node before you change anything, as in [P5](#p5-reverse-nodes-in-k-group-leetcode-25-hard). "Doubly linked list" is the new part: every `next` **and** every `prev` must be right at the end. "O(1) extra space" and "do not change values" force relinking.

**Brute force:** Store the node pointers in an array, reverse each full block there, and relink in array order. O(n) time, but O(n) extra space, which is forbidden.

**Key idea:** In reversed order, a node's two neighbors trade sides. So swap `prev` and `next` in each node of a group. After a swap, the old next node is in `prev`, so step there. Now every link **between two group nodes** is right. Four links at the edges are still wrong, so you set them by hand.

```text
old       before <-> first <-> ... <-> kth <-> after
wanted    before <-> kth <-> ... <-> first <-> after

front edge    kth->prev = before       before->next = kth      (no before: kth is the new head)
back edge     first->next = after      after->prev = first     (only if after exists)
```

This code uses no dummy node: the new head's `prev` would point to it, and you would have to reset it.

**Dry run:** on the example, one row for each round of the group loop.

| Round | before | first | kth | after | List after the round |
|---|---|---|---|---|---|
| 1 | none | 1 | 3 | 4 | `3 2 1 4 5 6 7` |
| 2 | 1 | 4 | 6 | 7 | `3 2 1 6 5 4 7` |
| 3 | 4 | 7 | does not exist | | no change, so stop |

Round 2 in detail. Each row shows one node just after that step.

| Step | Node | Its prev | Its next |
|---|---|---|---|
| swap | 4 | 5 | 1 |
| swap | 5 | 6 | 4 |
| swap | 6 | 7 | 5 |
| front edge, `kth->prev` | 6 | 1 | 5 |
| front edge, `before->next` | 1 | 2 | 6 |
| back edge, `first->next` | 4 | 5 | 7 |
| back edge, `after->prev` | 7 | 4 | null |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int val;
    Node* prev = nullptr;
    Node* next = nullptr;
    explicit Node(int x) : val(x) {}
};

class Solution {
public:
    Node* reverseKGroup(Node* head, int k) {
        Node* before = nullptr;  // last node of the part already done
        Node* first = head;      // first node of the next group
        while (first != nullptr) {
            Node* kth = first;
            for (int i = 1; i < k && kth != nullptr; i++) kth = kth->next;  // a huge k ends early
            if (kth == nullptr) break;  // not a full group: do not touch it

            Node* after = kth->next;
            for (Node* current = first; current != after; current = current->prev) {
                swap(current->prev, current->next);  // the old next is now in prev
            }
            kth->prev = before;
            if (before != nullptr) before->next = kth;
            else head = kth;  // the first group gives the new head
            first->next = after;
            if (after != nullptr) after->prev = first;
            before = first;  // first is now the last node of this group
            first = after;
        }
        return head;
    }
};

Node* build(const vector<int>& values) {
    Node* head = nullptr;
    for (int i = (int)values.size() - 1; i >= 0; i--) {
        Node* node = new Node(values[i]);
        node->next = head;
        if (head != nullptr) head->prev = node;
        head = node;
    }
    return head;
}

vector<int> run(const vector<int>& values, int k) {
    Solution solution;
    vector<int> result;
    Node* last = nullptr;
    for (Node* node = solution.reverseKGroup(build(values), k); node != nullptr; node = node->next) {
        assert(node->prev == last);  // every backward link, including the head's nullptr
        result.push_back(node->val);
        last = node;
    }
    while (last != nullptr) {  // free from the tail
        Node* earlier = last->prev;
        delete last;
        last = earlier;
    }
    return result;
}

int main() {
    assert((run({1, 2, 3, 4, 5, 6, 7}, 3) == vector<int>{3, 2, 1, 6, 5, 4, 7}));
    assert(run({}, 2).empty());                                // empty list
    assert((run({1, 2}, 1000000000) == vector<int>{1, 2}));    // k is larger than n
    assert((run({1, 2, 3}, 1) == vector<int>{1, 2, 3}));       // nothing moves
    // The last group ends at the tail: no node after it.
    assert((run({1, 2, 3, 4}, 2) == vector<int>{2, 1, 4, 3}));
    assert((run({1, 2, 3, 4}, 4) == vector<int>{4, 3, 2, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. Each node in a full group is walked once to find `kth` and swapped once. The leftover nodes are walked once, and the walk stops at the end even for a huge k. O(1) space.

**Edge cases:** an empty list; `k = 1`; `k > n`; n divisible by k, where the last `after` is `nullptr`.

**Follow-up:** "Also reverse the short last group." Walk while `i < k && kth->next != nullptr`. Then `kth` stops on the last node that exists. The rest of the code stays the same.

## Common pitfalls

1. **Turning the arrow before saving the next node.** `current->next = previous; current = current->next;` sends `current` backward. The rest of the list is lost. Save `following` first.
2. **Returning `head` or `current`.** After a full reversal, `head` is the last node and `current` is `nullptr`. Return `previous`.
3. **Forgetting `head->next = nullptr` in the recursive version.** The first two nodes then point at each other, and a walk over the list never ends.
4. **Forgetting one of the two joins.** Without `before->next = previous`, most of the block disappears from the list. Without `first->next = current`, everything after the block disappears.
5. **No dummy node.** When the block starts at `head`, the old `head` becomes the end of the block. Returning it loses the nodes now in front. Use a dummy and return `dummy.next`.
6. **Moving `before` to the new first node of a group.** The next group would then start inside the group you just reversed. Move `before` to the **last** node, which is the old first one.
7. **Turning arrows before you check the group size.** In k-group, the short tail must stay as it is. Find the k-th node first.
8. **Trusting the planned group size.** In the even length problem, the last group may be short. Decide with the real count.

## Practice list

- [ ] [Reverse String II](https://leetcode.com/problems/reverse-string-ii/) (LeetCode 541, Easy): the same group loop on a string. Reverse the first k characters of every block of 2k. Unlike k-group, a last part shorter than k is reversed too.
- [ ] [Remove Nodes From Linked List](https://leetcode.com/problems/remove-nodes-from-linked-list/) (LeetCode 2487, Medium): reverse, keep the largest value seen, drop smaller nodes, then reverse back.
- [ ] [Sort Linked List Already Sorted Using Absolute Values](https://leetcode.com/problems/sort-linked-list-already-sorted-using-absolute-values/) (LeetCode 2046, Medium, Premium): use front insertion for each negative node.
- [ ] [Print Immutable Linked List in Reverse](https://leetcode.com/problems/print-immutable-linked-list-in-reverse/) (LeetCode 1265, Medium, Premium): you cannot change links, so reversal is not allowed. Use recursion, then think about using less memory.
- [ ] [Binary Tree Upside Down](https://leetcode.com/problems/binary-tree-upside-down/) (LeetCode 156, Medium, Premium): the save-then-turn loop along the left edge of a tree.

## Interview questions

<details>
<summary><strong>Q1. Why do you need three pointers to reverse a list?</strong></summary>

I need `current`, the node I am changing, and `previous`, the node it must point to. Writing `current->next = previous` destroys the only link to the rest of the list. So I save that link in `following` before I write.

</details>

<details>
<summary><strong>Q2. Loop or recursion: which would you use?</strong></summary>

Both take O(n) time. The loop uses O(1) extra space. The recursion uses O(n) stack space, so a very long list can overflow the stack. I would write the loop in real code.

</details>

<details>
<summary><strong>Q3. What does a dummy node give you here?</strong></summary>

It gives the first real node a node before it. Then a block that starts at the head needs no special code. I return `dummy.next`, which is right whether the head changed or not.

</details>

<details>
<summary><strong>Q4. The k-group solution has loops inside a loop. Why is it still O(n)?</strong></summary>

The inner loops work only on the current group. One walks k nodes to find the end, and one turns those k nodes. Then the outer loop moves past the group and never comes back. So each node is handled a constant number of times.

</details>

<details>
<summary><strong>Q5. How would you test a list reversal?</strong></summary>

I would test an empty list, one node and two nodes. For a block, I would test a block at the head, at the tail and in the middle. I would also check that the list ends in `nullptr`, because a wrong link can create a loop.

</details>

<details>
<summary><strong>Q6. Can you check that a list is a palindrome with O(1) extra space?</strong></summary>

Yes. I find the middle with fast and slow pointers and reverse the second half in place. Then I compare the two halves node by node. If the caller needs the list unchanged, I reverse the second half again before I return.

</details>
