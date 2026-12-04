# Linked List Problems

> **Level:** Intermediate · **Priority:** T1 · **Time:** 300 min · **Read first:** [Singly Linked List](01-singly-linked-list.md) · **Next:** [Stack From Zero](05-stack-from-zero.md)

Most linked list questions are built from a few small moves: cut, relink, join and copy. This chapter gives you a recipe for each move and shows how to see which recipes a new problem needs. It assumes that you know nodes, pointers and the basic list operations.

## Quick revision

- A list problem is about arrows. Draw the list **before** and **after**, then list every `next` that must change.
- **Dummy node:** a fake node in front. Use it when the head may change or when you build a new list.
- **Tail pointer:** the last node of the list you are building. Append with `tail = tail->next = node;`.
- **Two lists at once:** compare the two heads (merge), add the two heads (carry), or take turns (zip).
- Loop with `while (a && b)` and attach the rest, or with `while (a || b)` when leftover nodes still need work.
- **Count the length first** when the answer depends on n: rotate (`k % n`), split into k parts (`n / k` and `n % k`).
- **To cut a list** you need the node **before** the cut. To keep m nodes, walk m - 1 steps from the head.
- After splitting into chains, **set the last `next` of the result to `nullptr`**. A forgotten arrow can make a cycle.
- **Hash set of values:** "is this node chosen?" in O(1) on average.
- **Hash map of nodes:** the key is the node's address. It maps an original node to its copy.
- **Prefix sum plus hash map:** two equal prefix sums mean that the nodes between them sum to 0.
- **Weaving:** put each copy right after its original. Then the copy of `x` is `x->next`, with no hash map.
- **Neighbours that keep merging:** a doubly linked list of indexes, plus a heap that skips stale entries.
- **Sorting a list:** use merge sort. It is O(n log n) in the worst case and needs no index access.
- **Carry with the most significant digit first:** reverse the list, use recursion, or use a trick (last digit that is not 9; for doubling, look one node ahead).

## How to recognize it

Ask these four questions. The first must be yes, and no row of the "Not this pattern if" table may fit. The other three choose the recipe.

1. Is the data a linked list, must you build a chain of nodes, or do array neighbours keep merging?
2. Can the first node change or disappear? Then start with a dummy node.
3. Does a position depend on the length, such as "from the end", "rotate" or "equal parts"? Then count first.
4. Must you find some other node quickly (a copy, a chosen value, an earlier sum)? Then use a hash table or weaving.

| Words in the problem | What they tell you |
|---|---|
| "return the new head", "the head may be removed" | Dummy node |
| "two sorted lists", "two numbers", "combine" | Walk two lists at once |
| "remove from the a-th to the b-th node", "insert list2 into list1" | Walk to the nodes on both sides of the gap, then rejoin |
| "all smaller values first", "group by", "keep the relative order" | One dummy chain per group, then join the chains |
| "rotate by k", where k may be huge | Count the length, then use `k % n` |
| "split into k parts", "as equal as possible" | Count the length, then compute the part sizes |
| "values that appear in the array `nums`" | Put `nums` in a hash set |
| "consecutive nodes that sum to zero" | Prefix sums, with a hash map from sum to node |
| "deep copy", "clone", "random pointer" | Map each original to its copy, or weave |
| "sort the list", "O(n log n)" | Merge sort. "O(1) memory" asks for the bottom-up form |
| "most significant digit is at the head" | The carry moves against the arrows |
| "mostly zeros", "huge exponents" | Keep one node for each non-zero entry |
| "flatten", and later "restore the original" | Note where each spliced list ended, then undo the newest splice first |
| "replace the adjacent pair with the smallest sum", again and again | A linked list of indexes plus a heap |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "middle node", "cycle" | [Fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md) | Two speeds find these in O(1) space. |
| "reverse a sublist", "reverse in groups" | [In-place linked list reversal](../05-core-patterns/11-in-place-linked-list-reversal.md) | The main work is turning arrows around. |
| "merge k sorted lists" with large k | [K-way merge](../05-core-patterns/16-k-way-merge.md) | A heap picks the smallest of k heads quickly. |
| "next greater node" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | You must remember all nodes that still wait for an answer. |
| "remove any node in O(1)", "cache" | [LRU and LFU cache](../13-design-problems/01-lru-and-lfu-cache.md) | It needs a hash map plus a doubly linked list. |
| Many reads of position i | Copy the values into a `vector` | A list walks to every position. |
| "subarray sums to zero" in an array | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | Same idea, but there are no nodes to relink. |

## 1. The idea in plain English

Think of a train. To reorder the carriages, you do not build new carriages. You unhook them and hook them in a new order. In a list, the carriages are nodes and the hooks are `next` pointers.

A tiny task: **put the even values before the odd values, and keep the order inside each group.**

```text
3 -> 8 -> 5 -> 2 -> null
```

Make two empty chains. Visit each node once and hook it to the end of one chain.

| Step | Node | Goes to | Even chain | Odd chain |
|---|---|---|---|---|
| 1 | 3 | odd | empty | 3 |
| 2 | 8 | even | 8 | 3 |
| 3 | 5 | odd | 8 | 3, 5 |
| 4 | 2 | even | 8, 2 | 3, 5 |

Now join them: the last even node (2) points to the first odd node (3). The last odd node (5) must point to `null`.

```text
8 -> 2 -> 3 -> 5 -> null
```

That last step matters. Node 5 still holds its old arrow to node 2. If you keep it, the list becomes `8, 2, 3, 5, 2, 3, 5, ...` and never ends.

## 2. The six recipes

### Recipe 1: dummy node and tail

A **dummy node** is a fake node placed before the real ones. A **tail pointer** points to the last node of the chain you are building.

```text
start:       dummy -> null          tail = dummy
append 8:    dummy -> 8             tail = 8
append 2:    dummy -> 8 -> 2        tail = 2
result:      dummy.next
```

The first append needs no special case, because `tail` always points to a real object. Declare the dummy on the stack with `ListNode dummy;`. Never return `&dummy`, because it dies when the function ends. Return `dummy.next`.

### Recipe 2: two lists at once

Keep one pointer in each list. The three common shapes differ only in how you choose.

| Shape | At each step | When one list ends | Example |
|---|---|---|---|
| Merge | Take the smaller head | Attach the rest of the other | [P11](#p11-sort-list-leetcode-148-medium) |
| Combine | Take the larger key, or join equal keys | Copy the rest, one term at a time | [P8](#p8-polynomial-addition-with-linked-lists-classic-medium) |
| Zip | Take one node from each, in turns | Attach the rest of the other | The code below |

```cpp compile
struct ListNode {
    int val;
    ListNode* next;
};

// Zip: a1, b1, a2, b2, ... The leftover goes at the end.
ListNode* zip(ListNode* a, ListNode* b) {
    ListNode dummy{0, nullptr};
    ListNode* tail = &dummy;
    while (a && b) {
        tail = tail->next = a;
        a = a->next;  // read it now: the next append overwrites this arrow
        tail = tail->next = b;
        b = b->next;
    }
    tail->next = a ? a : b;
    return dummy.next;
}
```

Adding two numbers digit by digit is a fourth shape. A missing node counts as 0, and the loop also runs while a carry is left. The [singly linked list chapter](01-singly-linked-list.md) solves it.

### Recipe 3: count the length first

One walk gives n. After that, "from the end" becomes "from the start".

| You want | Formula (positions start at 0) |
|---|---|
| The k-th node from the end (k = 1 is the last) | position `n - k`, for 1 <= k <= n |
| Rotate right by k | `k %= n`, and the new head is at position `(n - k) % n` |
| Split into k parts | every part gets `n / k` nodes, and the first `n % k` parts get one more |

Check for n = 0 before any `% n`, because dividing by zero crashes the program.

### Recipe 4: split and rejoin

To cut a list, stand on the last node of the front piece.

```text
keep 2 nodes: walk 1 step from the head

1 -> 2 -> 3 -> 4
     ^ last
rest = last->next;         save the back piece
last->next = nullptr;      cut

front: 1 -> 2              rest: 3 -> 4
```

To rejoin, point the tail of one piece at the head of the next. Save every head you will need **before** you change an arrow that leads to it.

### Recipe 5: hash table of nodes

A list cannot jump. A hash table gives you the jump, in O(1) on average.

| Question | Key | Value |
|---|---|---|
| Is this value chosen? | node value | none (a set) |
| Where is the copy of this node? | address of the original | address of the copy |
| Where did this running sum last appear? | prefix sum | node |

### Recipe 6: weave copies between originals

Insert each copy right after its original.

```text
originals:   A -> B -> C
woven:       A -> A' -> B -> B' -> C -> C'
```

Now the copy of any original `x` is `x->next`. The list itself does the work of the hash map. At the end you unweave the two lists. [P9](#p9-copy-list-with-random-pointer-leetcode-138-medium) uses this.

## 3. Solved problems

In the tests, `build` makes a list from a `vector` and `values` reads it back. The tests do not free every node.
In an interview, say who owns removed nodes.

### P1. Sort a Linked List of 0s, 1s and 2s (Classic, Easy)

**Problem:** Every node holds 0, 1 or 2. Relink the nodes so that all 0s come first, then all 1s, then all 2s. Do not change any value.

**Example:** `1 -> 2 -> 0 -> 1 -> 0` gives `0 -> 0 -> 1 -> 1 -> 2`.

**Pattern:** Linked list manipulation

**How to recognize it:** There is a small, fixed number of groups, and you must move whole nodes. That is "one chain per group, then join".

**Brute force:** Sort a `vector` of node pointers and relink. O(n log n) time, O(n) space.

**Key idea:** Make three dummy chains and append each node to its chain. Join **from the back**: first hook the 2s after the 1s, then hook the result after the 0s. This order handles an empty middle chain with no `if`. If there are no 1s, the tail of that chain is its dummy, so the dummy now points at the 2s.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* n = nullptr) : val(x), next(n) {}
};

class Solution {
public:
    ListNode* sortZeroOneTwo(ListNode* head) {
        ListNode dummy[3];
        ListNode* tail[3] = {&dummy[0], &dummy[1], &dummy[2]};
        for (ListNode* node = head; node; node = node->next) {
            tail[node->val] = tail[node->val]->next = node;
        }
        tail[2]->next = nullptr;        // its old arrow may point back into the list
        tail[1]->next = dummy[2].next;  // join from the back
        tail[0]->next = dummy[1].next;
        return dummy[0].next;
    }
};

ListNode* build(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) tail = tail->next = new ListNode(v);
    return dummy.next;
}

vector<int> values(ListNode* head) {
    vector<int> out;
    for (; head; head = head->next) out.push_back(head->val);
    return out;
}

int main() {
    Solution s;
    assert((values(s.sortZeroOneTwo(build({1, 2, 0, 1, 0}))) == vector<int>{0, 0, 1, 1, 2}));
    assert(s.sortZeroOneTwo(nullptr) == nullptr);
    assert((values(s.sortZeroOneTwo(build({2, 0, 2, 0}))) == vector<int>{0, 0, 2, 2}));  // no 1s
    assert((values(s.sortZeroOneTwo(build({2, 0}))) == vector<int>{0, 2}));  // old arrow 2 -> 0
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one visit per node. O(1) extra space: three dummies and three pointers.

### P2. Merge In Between Linked Lists ([LeetCode 1669](https://leetcode.com/problems/merge-in-between-linked-lists/), Medium)

**Problem:** Remove the nodes of `list1` from position `a` to position `b` (from 0), and put all of `list2` in their place. The limits are `1 <= a <= b < length - 1`, so the first and the last node of `list1` always stay. `list2` is not empty.

**Example:** `list1 = 10,1,13,6,9,5`, `a = 3`, `b = 4`, `list2 = 100,101` gives `10,1,13,100,101,5`.

**Pattern:** Linked list manipulation

**How to recognize it:** Positions are given, and a whole block is replaced. Only two arrows around the block must change.

**Key idea:** Find `before`, the node at position `a - 1`, and `after`, the node at position `b + 1`.

```text
list1:     10 -> 1 -> 13 -> 6 -> 9 -> 5
                      ^     ^    ^    ^
                      |     removed   after
                      before
list2:     100 -> 101

before->next = 100      101->next = after
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* n = nullptr) : val(x), next(n) {}
};

class Solution {
public:
    ListNode* mergeInBetween(ListNode* list1, int a, int b, ListNode* list2) {
        ListNode* before = list1;
        for (int i = 0; i < a - 1; i++) before = before->next;
        ListNode* after = before;  // at position a - 1, it must reach b + 1
        for (int i = a - 1; i <= b; i++) after = after->next;
        before->next = list2;
        ListNode* tail = list2;
        while (tail->next) tail = tail->next;
        tail->next = after;
        return list1;
    }
};

ListNode* build(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) tail = tail->next = new ListNode(v);
    return dummy.next;
}

vector<int> values(ListNode* head) {
    vector<int> out;
    for (; head; head = head->next) out.push_back(head->val);
    return out;
}

int main() {
    Solution s;
    auto run = [&](vector<int> first, int a, int b, vector<int> second) {
        return values(s.mergeInBetween(build(first), a, b, build(second)));
    };
    assert((run({10, 1, 13, 6, 9, 5}, 3, 4, {100, 101}) == vector<int>{10, 1, 13, 100, 101, 5}));
    assert((run({0, 1, 2}, 1, 1, {7}) == vector<int>{0, 7, 2}));  // smallest case
    assert((run({0, 1, 2, 3}, 1, 2, {7, 8}) == vector<int>{0, 7, 8, 3}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time: at most one walk along each list. O(1) extra space.

**Follow-up:** "What if `a` can be 0?" Put a dummy node before `list1`, start `before` there, walk `a` steps, and return `dummy.next`.

### P3. Linked List Components ([LeetCode 817](https://leetcode.com/problems/linked-list-components/), Medium)

**Problem:** The list holds different values, and `nums` holds some of them. Count the groups: a group is a longest run of neighbouring nodes whose values are all in `nums`.

**Example:** list `0,1,2,3` with `nums = [0,1,3]` gives `2`: the groups are `0,1` and `3`.

**Pattern:** Hash map lookup, Linked list manipulation

**How to recognize it:** For every node you ask "is this value in `nums`?". Neighbour means next in the **list**, not close in value.

**Brute force:** Search `nums` from the start for every node. That is O(n * m) time.

**Key idea:** Put `nums` in a hash set. Every group has exactly one last node. So count the chosen nodes whose next node is missing or not chosen.

**Dry run:** list `0,1,2,3`, chosen `{0,1,3}`.

| Node | Chosen? | Next chosen? | Ends a group? | Count |
|---|---|---|---|---|
| 0 | yes | yes (1) | no | 0 |
| 1 | yes | no (2) | yes | 1 |
| 2 | no | yes (3) | no | 1 |
| 3 | yes | no next | yes | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* n = nullptr) : val(x), next(n) {}
};

class Solution {
public:
    int numComponents(ListNode* head, vector<int>& nums) {
        unordered_set<int> chosen(nums.begin(), nums.end());
        int groups = 0;
        for (ListNode* node = head; node; node = node->next) {
            bool endsHere = !node->next || !chosen.count(node->next->val);
            if (chosen.count(node->val) && endsHere) groups++;
        }
        return groups;
    }
};

ListNode* build(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) tail = tail->next = new ListNode(v);
    return dummy.next;
}

int main() {
    Solution s;
    auto run = [&](vector<int> list, vector<int> nums) { return s.numComponents(build(list), nums); };
    assert(run({0, 1, 2, 3}, {0, 1, 3}) == 2);
    assert(run({0}, {0}) == 1);
    assert(run({0, 1, 2, 3, 4}, {0, 2, 4}) == 3);  // every chosen node is alone
    assert(run({0, 2, 1}, {0, 1}) == 2);           // close values, but not neighbours
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time on average, for n nodes and m numbers. O(m) space for the set.

### P4. Plus One Linked List ([LeetCode 369](https://leetcode.com/problems/plus-one-linked-list/), Medium, Premium)

**Problem:** A list holds the digits of a non-negative number, most significant digit first. There are no leading zeros, except for the number 0 itself. Add one and return the list.

**Example:** `1 -> 2 -> 9 -> 9` gives `1 -> 3 -> 0 -> 0`, and `9 -> 9` gives `1 -> 0 -> 0`.

**Pattern:** Linked list manipulation

**How to recognize it:** A carry starts at the **last** digit and moves left, but you can only walk right.

**Brute force:** Copy the digits into a `vector` and add from the back. O(n) time, O(n) space.

**Key idea:** Adding one changes very little. The last digit that is not 9 goes up by 1. Every digit after it is a 9 and becomes 0. Digits before it stay. A dummy 0 in front covers the case where every digit is 9.

**Dry run:** on `1 -> 2 -> 9 -> 9`.

| Step | Node | Is it 9? | Last non-9 so far |
|---|---|---|---|
| start | dummy 0 | no | dummy |
| 1 | 1 | no | 1 |
| 2 | 2 | no | 2 |
| 3 | 9 | yes | 2 |
| 4 | 9 | yes | 2 |

Raise the 2 to 3 and clear the nines: `1 -> 3 -> 0 -> 0`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* n = nullptr) : val(x), next(n) {}
};

class Solution {
public:
    ListNode* plusOne(ListNode* head) {
        ListNode* dummy = new ListNode(0, head);  // on the heap: we may return it
        ListNode* lastNotNine = dummy;
        for (ListNode* node = head; node; node = node->next) {
            if (node->val != 9) lastNotNine = node;
        }
        lastNotNine->val++;
        for (ListNode* node = lastNotNine->next; node; node = node->next) node->val = 0;
        if (dummy->val == 1) return dummy;  // the number grew by one digit
        delete dummy;
        return head;
    }
};

ListNode* build(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) tail = tail->next = new ListNode(v);
    return dummy.next;
}

vector<int> values(ListNode* head) {
    vector<int> out;
    for (; head; head = head->next) out.push_back(head->val);
    return out;
}

int main() {
    Solution s;
    auto run = [&](vector<int> digits) { return values(s.plusOne(build(digits))); };
    assert((run({1, 2, 9, 9}) == vector<int>{1, 3, 0, 0}));
    assert((run({0}) == vector<int>{1}));
    assert((run({9, 9}) == vector<int>{1, 0, 0}));
    assert((run({1, 9, 0, 9}) == vector<int>{1, 9, 1, 0}));  // only the last 9 rolls over
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, at most two walks. O(1) extra space.

**Follow-up:** "Add any number k." [Reverse the list](../05-core-patterns/11-in-place-linked-list-reversal.md), add with a carry and reverse it back.

### P5. Double a Number Represented as a Linked List ([LeetCode 2816](https://leetcode.com/problems/double-a-number-represented-as-a-linked-list/), Medium)

**Problem:** A non-empty list holds the digits of a non-negative number, most significant digit first, with no leading zeros except for the number 0. Return the list of twice that number.

**Example:** `1 -> 8 -> 9` gives `3 -> 7 -> 8`, because 189 * 2 = 378.

**Pattern:** Linked list manipulation

**How to recognize it:** Again a carry moves against the arrows. The number can have thousands of digits, so you cannot convert it to an integer.

**Brute force:** Reverse, double with a carry, reverse back. It is a good O(n) answer with O(1) space, but there is a one-pass idea.

**Key idea:** When you double, the carry out of a digit is 1 **exactly when** the digit is 5 or more. The incoming carry is 0 or 1 and cannot change that. If d >= 5, then 2d is at least 10. If d <= 4, then 2d + 1 is at most 9. So each node only needs to look at the **next** digit.

**Dry run:** on `1 -> 8 -> 9`. The head is below 5, so no new node is needed.

| Node (old digit) | Next old digit | Carry in | 2d + carry | New digit |
|---|---|---|---|---|
| 1 | 8 | 1 | 3 | 3 |
| 8 | 9 | 1 | 17 | 7 |
| 9 | none | 0 | 18 | 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* n = nullptr) : val(x), next(n) {}
};

class Solution {
public:
    ListNode* doubleIt(ListNode* head) {
        if (head->val >= 5) head = new ListNode(0, head);  // room for the final carry
        for (ListNode* node = head; node; node = node->next) {
            // The next node still holds its old digit, because we move left to right.
            int carry = (node->next && node->next->val >= 5) ? 1 : 0;
            node->val = (node->val * 2 + carry) % 10;
        }
        return head;
    }
};

ListNode* build(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) tail = tail->next = new ListNode(v);
    return dummy.next;
}

vector<int> values(ListNode* head) {
    vector<int> out;
    for (; head; head = head->next) out.push_back(head->val);
    return out;
}

int main() {
    Solution s;
    auto run = [&](vector<int> digits) { return values(s.doubleIt(build(digits))); };
    assert((run({1, 8, 9}) == vector<int>{3, 7, 8}));
    assert((run({0}) == vector<int>{0}));
    assert((run({9, 9, 9}) == vector<int>{1, 9, 9, 8}));
    assert((run({5}) == vector<int>{1, 0}));
    assert((run({4, 5}) == vector<int>{9, 0}));  // 4 receives a carry but sends none
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) extra space, plus at most one new node.

**Follow-up:** "Does this work for tripling?" No. With the digit 3, 3 * 3 + 0 = 9 sends no carry, but 3 * 3 + 1 = 10 does. So a carry can depend on all the digits to the right.

### P6. Split Linked List in Parts ([LeetCode 725](https://leetcode.com/problems/split-linked-list-in-parts/), Medium)

**Problem:** Cut the list into `k >= 1` parts of neighbouring nodes. Part sizes differ by at most 1, and earlier parts are never smaller than later ones. Some parts may be empty.

**Example:** `1..10` with `k = 3` gives `[1,2,3,4] [5,6,7] [8,9,10]`. `1,2,3` with `k = 5` gives `[1] [2] [3] [] []`.

**Pattern:** Linked list manipulation

**How to recognize it:** "As equal as possible" depends on the total length, which a list does not tell you.

**Key idea:** Count n. Every part gets `n / k` nodes, and the first `n % k` parts get one extra. Then walk and cut.

**Dry run:** `n = 10`, `k = 3`, so each part gets 3, and 1 part gets one more.

| Part | Size | Nodes | Left after the cut |
|---|---|---|---|
| 0 | 4 | 1 to 4 | 5 to 10 |
| 1 | 3 | 5 to 7 | 8 to 10 |
| 2 | 3 | 8 to 10 | nothing |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* n = nullptr) : val(x), next(n) {}
};

class Solution {
public:
    vector<ListNode*> splitListToParts(ListNode* head, int k) {
        int n = 0;
        for (ListNode* node = head; node; node = node->next) n++;
        vector<ListNode*> parts(k, nullptr);
        ListNode* node = head;
        for (int i = 0; i < k && node; i++) {
            parts[i] = node;
            int size = n / k + (i < n % k ? 1 : 0);
            for (int step = 1; step < size; step++) node = node->next;  // last node of the part
            ListNode* rest = node->next;
            node->next = nullptr;
            node = rest;
        }
        return parts;
    }
};

ListNode* build(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) tail = tail->next = new ListNode(v);
    return dummy.next;
}

vector<vector<int>> run(vector<int> list, int k) {
    vector<vector<int>> out;
    for (ListNode* part : Solution().splitListToParts(build(list), k)) {
        out.emplace_back();
        for (; part; part = part->next) out.back().push_back(part->val);
    }
    return out;
}

int main() {
    using Parts = vector<vector<int>>;
    assert((run({1, 2, 3, 4, 5, 6, 7, 8, 9, 10}, 3) == Parts{{1, 2, 3, 4}, {5, 6, 7}, {8, 9, 10}}));
    assert((run({1, 2, 3}, 5) == Parts{{1}, {2}, {3}, {}, {}}));
    assert((run({}, 2) == Parts{{}, {}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + k) time. O(1) extra space, apart from the returned array of k heads.

### P7. Rotate List ([LeetCode 61](https://leetcode.com/problems/rotate-list/), Medium)

**Problem:** Rotate the list to the right by `k` places. One rotation moves the last node to the front. The limits are `0 <= k <= 2 * 10^9`.

**Example:** `1,2,3,4,5` with `k = 2` gives `4,5,1,2,3`.

**Pattern:** Linked list manipulation

**How to recognize it:** "Rotate" with a huge `k` means that only `k % n` matters, so you need n.

**Brute force:** Move the last node to the front, k times. That is O(n * k) time, far too slow for a huge k.

**Key idea:** Join the tail to the head to make a ring. Then cut the ring in the right place. The new tail is at position `n - k - 1` (from 0), after `k %= n`.

```text
n = 5, k = 2

ring:   1 -> 2 -> 3 -> 4 -> 5 -> back to 1
                  ^    ^
           new tail    new head
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* n = nullptr) : val(x), next(n) {}
};

class Solution {
public:
    ListNode* rotateRight(ListNode* head, int k) {
        if (!head) return nullptr;  // also protects k % n from n = 0
        int n = 1;
        ListNode* tail = head;
        while (tail->next) {
            tail = tail->next;
            n++;
        }
        k %= n;
        tail->next = head;  // ring
        ListNode* newTail = head;
        for (int i = 0; i < n - k - 1; i++) newTail = newTail->next;
        ListNode* newHead = newTail->next;
        newTail->next = nullptr;  // cut the ring
        return newHead;
    }
};

ListNode* build(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) tail = tail->next = new ListNode(v);
    return dummy.next;
}

vector<int> values(ListNode* head) {
    vector<int> out;
    for (; head; head = head->next) out.push_back(head->val);
    return out;
}

int main() {
    Solution s;
    auto run = [&](vector<int> list, int k) { return values(s.rotateRight(build(list), k)); };
    assert((run({1, 2, 3, 4, 5}, 2) == vector<int>{4, 5, 1, 2, 3}));
    assert((run({0, 1, 2}, 4) == vector<int>{2, 0, 1}));
    assert((run({}, 7) == vector<int>{}));
    assert((run({1, 2}, 2) == vector<int>{1, 2}));  // k is a multiple of n
    assert((run({1, 2, 3}, 2000000000) == vector<int>{2, 3, 1}));  // remainder 2
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, at most two walks. O(1) extra space.

### P8. Polynomial Addition With Linked Lists (Classic, Medium)

**Problem:** A polynomial is a list of terms (coefficient, exponent), sorted by exponent from high to low. Each exponent appears once, and no coefficient is 0. Add two polynomials into a new list of the same form.

**Example:** (3x^4 + 2x^2 + 5) + (4x^3 - 2x^2 + 1) = 3x^4 + 4x^3 + 6.

**Pattern:** Linked list manipulation

**How to recognize it:** Two inputs sorted by the same key, and equal keys must be combined. This is a merge with one extra case.

**Brute force:** For each term, search the other list for its exponent: O(n * m) time.

**Key idea:** Compare the two front exponents. The larger one goes to the result first. If they are equal, add the coefficients, and **drop the term if the sum is 0**.

**Dry run:** on the example.

| a front | b front | Action | Result so far |
|---|---|---|---|
| 3x^4 | 4x^3 | take a | 3x^4 |
| 2x^2 | 4x^3 | take b | 3x^4 + 4x^3 |
| 2x^2 | -2x^2 | sum is 0, drop | 3x^4 + 4x^3 |
| 5 | 1 | add, append 6 | 3x^4 + 4x^3 + 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Term {
    long long coef;
    int exp;
    Term* next;
    Term(long long c = 0, int e = 0, Term* n = nullptr) : coef(c), exp(e), next(n) {}
};

Term* addPolynomials(const Term* a, const Term* b) {
    Term dummy;
    Term* tail = &dummy;
    while (a || b) {
        long long coef;
        int exp;
        if (!b || (a && a->exp > b->exp)) {
            coef = a->coef, exp = a->exp, a = a->next;
        } else if (!a || b->exp > a->exp) {
            coef = b->coef, exp = b->exp, b = b->next;
        } else {  // same exponent
            coef = a->coef + b->coef, exp = a->exp, a = a->next, b = b->next;
        }
        if (coef != 0) tail = tail->next = new Term(coef, exp);
    }
    return dummy.next;
}

using Poly = vector<pair<long long, int>>;  // (coefficient, exponent)

Term* build(const Poly& terms) {
    Term dummy;
    Term* tail = &dummy;
    for (auto [c, e] : terms) tail = tail->next = new Term(c, e);
    return dummy.next;
}

Poly add(const Poly& x, const Poly& y) {
    Poly out;
    for (Term* t = addPolynomials(build(x), build(y)); t; t = t->next) out.push_back({t->coef, t->exp});
    return out;
}

int main() {
    assert((add({{3, 4}, {2, 2}, {5, 0}}, {{4, 3}, {-2, 2}, {1, 0}}) == Poly{{3, 4}, {4, 3}, {6, 0}}));
    assert((add({}, {{7, 1}}) == Poly{{7, 1}}));
    assert((add({{1, 5}, {-1, 0}}, {{-1, 5}, {1, 0}}) == Poly{}));  // everything cancels
    assert((add({{2000000000, 1}}, {{2000000000, 1}}) == Poly{{4000000000LL, 1}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time, because each step uses up at least one term. O(n + m) space for the result.

**Follow-up:** "Multiply two polynomials." Add the product of every pair of terms into a `map` from exponent to coefficient, then skip the zero totals: O(n * m * log(n * m)) time.

### P9. Copy List with Random Pointer ([LeetCode 138](https://leetcode.com/problems/copy-list-with-random-pointer/), Medium)

**Problem:** Each node has `next` and `random`. `random` points to any node of the list, or to null. Build a **deep copy**: all new nodes, with the same shape, and no pointer into the old list.

**Example:** nodes A(7), B(13), C(11), where A's random is null, B's is A and C's is B. The copy has three new nodes A', B', C' with random null, A' and B'.

**Pattern:** Hash map lookup, Linked list manipulation

**How to recognize it:** "Deep copy" of a structure with pointers to arbitrary nodes. A random pointer may point forward, to a node you have not copied yet.

**Brute force:** For each `random`, walk the original to find the target's position, then walk the copy to the same position. O(n^2) time.

**Key idea:** Version 1 uses a hash map. First create every copy and store `original -> copy`. Then set both pointers of each copy by looking them up. Two passes mean that every target already exists.

Version 2 uses **weaving** (recipe 6). After weaving, `B->random` is A and `A->next` is A', so set `B'->random` to `B->random->next`. Set every random pointer before you unweave, because this step needs the woven shape.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Node {
public:
    int val;
    Node* next;
    Node* random;
    Node(int v) : val(v), next(nullptr), random(nullptr) {}
};

// Version 1: O(n) extra space.
Node* copyWithMap(Node* head) {
    unordered_map<Node*, Node*> copyOf;
    for (Node* n = head; n; n = n->next) copyOf[n] = new Node(n->val);
    for (Node* n = head; n; n = n->next) {
        copyOf[n]->next = copyOf[n->next];  // for the key nullptr, [] gives nullptr
        copyOf[n]->random = copyOf[n->random];
    }
    return copyOf[head];
}

// Version 2: weaving, O(1) extra space.
class Solution {
public:
    Node* copyRandomList(Node* head) {
        for (Node* n = head; n; n = n->next->next) {
            Node* copy = new Node(n->val);
            copy->next = n->next;
            n->next = copy;
        }
        for (Node* n = head; n; n = n->next->next) {
            if (n->random) n->next->random = n->random->next;
        }
        Node dummy(0);
        Node* tail = &dummy;
        for (Node* n = head; n; n = n->next) {
            Node* copy = n->next;
            tail = tail->next = copy;
            n->next = copy->next;  // give the original its old arrow back
        }
        return dummy.next;
    }
};

// Each pair is (value, position of random), with -1 for null.
using Shape = vector<pair<int, int>>;

Node* build(const Shape& shape) {
    vector<Node*> nodes(shape.size() + 1, nullptr);  // the last entry stays null
    for (int i = (int)shape.size() - 1; i >= 0; i--) {
        nodes[i] = new Node(shape[i].first);
        nodes[i]->next = nodes[i + 1];
    }
    for (int i = 0; i < (int)shape.size(); i++) {
        if (shape[i].second >= 0) nodes[i]->random = nodes[shape[i].second];
    }
    return nodes[0];
}

Shape read(Node* head) {
    unordered_map<Node*, int> position{{nullptr, -1}};
    int i = 0;
    for (Node* n = head; n; n = n->next) position[n] = i++;
    Shape shape;
    for (Node* n = head; n; n = n->next) shape.push_back({n->val, position.at(n->random)});
    return shape;  // at() throws if random leaves this list
}

void check(const Shape& shape) {
    Node* head = build(shape);
    for (Node* copy : {copyWithMap(head), Solution().copyRandomList(head)}) {
        assert(read(copy) == shape);
        for (Node *x = head, *y = copy; x; x = x->next, y = y->next) assert(x != y);
    }
    assert(read(head) == shape);  // the original is unchanged
}

int main() {
    check({{7, -1}, {13, 0}, {11, 1}});
    check({});
    check({{1, 0}});                   // points to itself
    check({{3, 2}, {3, 0}, {3, -1}});  // equal values, forward pointer
    cout << "All tests passed\n";
}
```

**Complexity:** Version 1 takes O(n) time on average and O(n) extra space for the map. Version 2 takes O(n) time and O(1) extra space, apart from the copy itself.

**Follow-up:** "What is the risk of weaving?" It changes the input for a while, so no other thread may read it.

### P10. Remove Zero Sum Consecutive Nodes from Linked List ([LeetCode 1171](https://leetcode.com/problems/remove-zero-sum-consecutive-nodes-from-linked-list/), Medium)

**Problem:** Delete runs of neighbouring nodes whose values sum to 0, again and again, until no such run is left. Any valid final list is accepted. There are at most 1000 nodes, with values from -1000 to 1000.

**Example:** `1,2,-3,3,1` gives `3,1` (remove `1,2,-3`). `1,2,1` is also accepted.

**Pattern:** Prefix sum with hash map

**How to recognize it:** "Consecutive" and "sum is zero", with negative values. A **prefix sum** is the sum from the start up to a node. The sum between two points is the difference of their prefix sums, so it is 0 exactly when they are equal.

**Brute force:** From every start, walk right and add. When the sum is 0, cut the run. That is O(n^2) time.

**Key idea:** A dummy node has prefix sum 0. In a first pass, store for each prefix sum the **last** node that has it. In a second pass, each kept node with sum s points to whatever follows the last node with sum s. Everything skipped sums to 0.

After the jump, sum s never appears again. So all prefix sums in the result differ, and no zero-sum run is left.

**Dry run:** on `1,2,-3,3,1`.

| Node | dummy | 1 | 2 | -3 | 3 | 1 |
|---|---|---|---|---|---|---|
| Prefix sum | 0 | 1 | 3 | 0 | 3 | 4 |

The last node for sum 0 is -3, and for sum 3 it is the node 3.

| Second pass at | Sum | Last node with this sum | New next |
|---|---|---|---|
| dummy | 0 | -3 | node 3 |
| 3 | 3 | itself | final 1 |
| final 1 | 4 | itself | null |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* n = nullptr) : val(x), next(n) {}
};

class Solution {
public:
    ListNode* removeZeroSumSublists(ListNode* head) {
        ListNode dummy(0, head);
        unordered_map<int, ListNode*> last;  // |sum| <= 1000 * 1000, so int is enough
        int sum = 0;
        for (ListNode* node = &dummy; node; node = node->next) {
            sum += node->val;
            last[sum] = node;  // later nodes overwrite earlier ones
        }
        sum = 0;
        for (ListNode* node = &dummy; node; node = node->next) {
            sum += node->val;
            node->next = last[sum]->next;
        }
        return dummy.next;
    }
};

ListNode* build(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) tail = tail->next = new ListNode(v);
    return dummy.next;
}

vector<int> values(ListNode* head) {
    vector<int> out;
    for (; head; head = head->next) out.push_back(head->val);
    return out;
}

int main() {
    Solution s;
    auto run = [&](vector<int> list) { return values(s.removeZeroSumSublists(build(list))); };
    assert((run({1, 2, -3, 3, 1}) == vector<int>{3, 1}));
    assert((run({1, -1}) == vector<int>{}));  // the head goes too
    assert((run({0}) == vector<int>{}));
    assert((run({1, 2, 3, -3, 4}) == vector<int>{1, 2, 4}));
    assert((run({1, -1, 1}) == vector<int>{1}));  // two runs overlap
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, with two passes and one hash operation per node. O(n) space for the map.

### P11. Sort List ([LeetCode 148](https://leetcode.com/problems/sort-list/), Medium)

**Problem:** Sort a linked list in ascending order. The follow-up asks for O(n log n) time and O(1) memory.

**Example:** `4,2,1,3` gives `1,2,3,4`.

**Pattern:** Divide and conquer, Linked list manipulation

**How to recognize it:** Sorting without index access. Merge sort only needs to walk forward and relink.

**Brute force:** Sort a copy in a `vector`: O(n log n) time, O(n) space.

**Key idea:** **Top-down:** cut the list in the middle, sort both halves, merge them. Find the middle with [fast and slow pointers](../05-core-patterns/03-fast-and-slow-pointers.md): `fast` moves two steps for each step of `slow`. **Bottom-up:** merge neighbouring pieces of width 1, then 2, then 4. This needs no recursion.

**Dry run:** bottom-up on `4,2,1,3`.

| Width | Pairs merged | List after the pass |
|---|---|---|
| 1 | (4)(2), (1)(3) | 2,4,1,3 |
| 2 | (2,4)(1,3) | 1,2,3,4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* n = nullptr) : val(x), next(n) {}
};

ListNode* mergeSorted(ListNode* a, ListNode* b) {
    ListNode dummy;
    ListNode* tail = &dummy;
    while (a && b) {
        if (b->val < a->val) {
            tail->next = b, b = b->next;
        } else {  // on ties, a goes first and keeps its place
            tail->next = a, a = a->next;
        }
        tail = tail->next;
    }
    tail->next = a ? a : b;
    return dummy.next;
}

// Top-down: O(log n) recursion stack.
class Solution {
public:
    ListNode* sortList(ListNode* head) {
        if (!head || !head->next) return head;
        ListNode* slow = head;
        ListNode* fast = head->next;  // so that two nodes split into 1 + 1
        while (fast && fast->next) {
            slow = slow->next;
            fast = fast->next->next;
        }
        ListNode* second = slow->next;
        slow->next = nullptr;
        return mergeSorted(sortList(head), sortList(second));
    }
};

// Keeps the first count nodes and returns the rest.
ListNode* cutAfter(ListNode* head, int count) {
    for (int i = 1; head && i < count; i++) head = head->next;
    if (!head) return nullptr;
    ListNode* rest = head->next;
    head->next = nullptr;
    return rest;
}

// Bottom-up: O(1) extra space.
ListNode* sortBottomUp(ListNode* head) {
    int n = 0;
    for (ListNode* node = head; node; node = node->next) n++;
    ListNode dummy(0, head);
    for (int width = 1; width < n; width *= 2) {
        ListNode* tail = &dummy;  // end of the part finished in this pass
        ListNode* rest = dummy.next;
        while (rest) {
            ListNode* left = rest;
            ListNode* right = cutAfter(left, width);
            rest = cutAfter(right, width);
            tail->next = mergeSorted(left, right);
            while (tail->next) tail = tail->next;
        }
    }
    return dummy.next;
}

ListNode* build(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) tail = tail->next = new ListNode(v);
    return dummy.next;
}

vector<int> values(ListNode* head) {
    vector<int> out;
    for (; head; head = head->next) out.push_back(head->val);
    return out;
}

int main() {
    assert((values(Solution().sortList(build({4, 2, 1, 3}))) == vector<int>{1, 2, 3, 4}));
    assert(sortBottomUp(nullptr) == nullptr);
    mt19937 rng(148);
    for (int round = 0; round < 300; round++) {
        vector<int> input(rng() % 20);
        for (int& v : input) v = (int)(rng() % 11) - 5;
        vector<int> expected = input;
        sort(expected.begin(), expected.end());
        assert(values(Solution().sortList(build(input))) == expected);
        assert(values(sortBottomUp(build(input))) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Both take O(n log n) time: there are about log n levels, and each costs O(n). Top-down uses O(log n) stack space. Bottom-up uses O(1) extra space.

**Follow-up:** "Why not heap sort?" To work in place, it needs index access. [Merge sort](../04-sorting-searching/02-merge-sort.md) explains the merge step in depth.

### P12. Quick Sort on a Linked List (Classic, Medium)

**Problem:** Sort a linked list with quick sort, by moving nodes and not values.

**Example:** `3,5,1,3,2` gives `1,2,3,3,5`.

**Pattern:** Divide and conquer, Linked list manipulation

**How to recognize it:** The interviewer asks for quick sort by name. On a list, its partition step is the three-chain split of P1.

**Key idea:** Take the value of a random node as the **pivot**, the value that you compare the others with. Split into three chains: smaller, same and larger. Sort the smaller and larger chains. The "same" chain is already in its final place, so many duplicates are cheap. The helper takes an `after` list and returns "this list sorted, followed by `after`". Then you never search for a tail to join.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0, ListNode* n = nullptr) : val(x), next(n) {}
};

class Solution {
    mt19937 rng{2024};

    ListNode* sortBefore(ListNode* head, ListNode* after) {
        if (!head) return after;
        int n = 0;
        for (ListNode* node = head; node; node = node->next) n++;
        ListNode* picked = head;
        for (int skip = rng() % n; skip > 0; skip--) picked = picked->next;
        int pivot = picked->val;
        ListNode smaller, same, larger;
        ListNode *smallerTail = &smaller, *sameTail = &same, *largerTail = &larger;
        for (ListNode* node = head; node; node = node->next) {
            ListNode*& tail = node->val < pivot ? smallerTail
                              : node->val > pivot ? largerTail : sameTail;
            tail = tail->next = node;
        }
        smallerTail->next = largerTail->next = nullptr;
        sameTail->next = sortBefore(larger.next, after);
        return sortBefore(smaller.next, same.next);  // same is never empty
    }

public:
    ListNode* quickSort(ListNode* head) { return sortBefore(head, nullptr); }
};

ListNode* build(const vector<int>& values) {
    ListNode dummy;
    ListNode* tail = &dummy;
    for (int v : values) tail = tail->next = new ListNode(v);
    return dummy.next;
}

vector<int> values(ListNode* head) {
    vector<int> out;
    for (; head; head = head->next) out.push_back(head->val);
    return out;
}

int main() {
    Solution s;
    auto run = [&](vector<int> list) { return values(s.quickSort(build(list))); };
    assert((run({3, 5, 1, 3, 2}) == vector<int>{1, 2, 3, 3, 5}));
    assert((run({4, 4, 4}) == vector<int>{4, 4, 4}));
    assert((run({}) == vector<int>{}));
    assert((run({0, -2, 7, -2}) == vector<int>{-2, -2, 0, 7}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) expected time with a random pivot, and O(n^2) in the worst case. The recursion stack is O(log n) expected and O(n) in the worst case. No new list nodes are allocated.

### P13. Flatten a Linked List With Bottom Pointers (Classic, Medium)

**Problem:** A top list is joined by `next`. Each top node starts a column joined by `bottom`, and each column is sorted in ascending order. Only top nodes use `next`. Return all nodes as one sorted list joined by `bottom`.

**Example:** the picture below gives `1,2,3,4,5,6,7`.

```text
1 -> 4 -> 2        arrows right: next
|    |    |        lines down:   bottom
5    6    3
|
7
```

**Pattern:** K-way merge, Linked list manipulation

**How to recognize it:** Several sorted lists must become one. Here they hang from a top list.

**Key idea:** Detach the columns. Merge them in pairs, then merge the results in pairs, until one is left. The picture goes from `(1,5,7) (4,6) (2,3)` to `(1,4,5,6,7) (2,3)` and then to one list.

Merging one column after another into a growing result also works. But the early nodes are walked again and again, which can cost O(N * c) for c columns. Pairs give O(N log c).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int data;
    Node* next;
    Node* bottom;
    Node(int v = 0) : data(v), next(nullptr), bottom(nullptr) {}
};

Node* mergeDown(Node* a, Node* b) {  // a loop, so that long columns use no stack
    Node dummy;
    Node* tail = &dummy;
    while (a && b) {
        Node*& smaller = b->data < a->data ? b : a;
        tail = tail->bottom = smaller;
        smaller = smaller->bottom;  // moves a or b, whichever was taken
    }
    tail->bottom = a ? a : b;
    return dummy.bottom;
}

Node* flatten(Node* root) {
    vector<Node*> columns;
    while (root) {
        columns.push_back(root);
        Node* right = root->next;
        root->next = nullptr;
        root = right;
    }
    if (columns.empty()) return nullptr;
    int c = columns.size();
    for (int step = 1; step < c; step *= 2) {
        for (int i = 0; i + step < c; i += 2 * step) {
            columns[i] = mergeDown(columns[i], columns[i + step]);
        }
    }
    return columns[0];
}

Node* build(const vector<vector<int>>& columns) {  // no column is empty
    Node top;
    Node* last = &top;
    for (const auto& column : columns) {
        last = last->next = new Node(column[0]);
        Node* low = last;
        for (int i = 1; i < (int)column.size(); i++) low = low->bottom = new Node(column[i]);
    }
    return top.next;
}

vector<int> run(const vector<vector<int>>& columns) {
    vector<int> out;
    for (Node* n = flatten(build(columns)); n; n = n->bottom) {
        assert(!n->next);
        out.push_back(n->data);
    }
    return out;
}

int main() {
    assert((run({{1, 5, 7}, {4, 6}, {2, 3}}) == vector<int>{1, 2, 3, 4, 5, 6, 7}));
    assert((run({}) == vector<int>{}));
    assert((run({{3, 3}}) == vector<int>{3, 3}));
    assert((run({{9}, {1, 9}, {0}, {2}, {1}}) == vector<int>{0, 1, 1, 2, 9, 9}));  // five columns
    cout << "All tests passed\n";
}
```

**Complexity:** O(N log c) time, for N nodes in c columns: each round walks at most N nodes. O(c) space for the vector of heads.

**Follow-up:** "Can a heap do it?" Yes, with the same bound. See [K-way merge](../05-core-patterns/16-k-way-merge.md).

### P14. Sparse Matrix With Linked Lists (Classic, Medium)

**Problem:** A **sparse matrix** has mostly zeros. Store only the other entries, with one linked list per row, sorted by column. Support set, get, add and transpose (swap rows and columns). Sizes must match, and indexes must be in range.

**Example:** in a 2 x 4 matrix, `[1:5 3:2][0:7]` means that row 0 holds 5 in column 1 and 2 in column 3, and row 1 holds 7 in column 0.

**Pattern:** Data structure implementation, Linked list manipulation

**How to recognize it:** The matrix is huge but nearly empty, and entries come and go. For fixed data, see the array forms in [matrix problems](../02-arrays-strings-hashing/05-matrix-problems.md).

**Key idea:** Each row has its own dummy node. `set` stops at the node before the column. Add is the merge of P8, row by row. Transpose reads rows in order, so appending to each new row keeps it sorted.

State after each operation on a 2 x 4 matrix `A`:

```text
start          [][]
set(0,1,5)     [1:5][]
set(0,3,2)     [1:5 3:2][]
set(1,0,7)     [1:5 3:2][0:7]
set(0,2,4)     [1:5 2:4 3:2][0:7]     insert in the middle
set(0,1,9)     [1:9 2:4 3:2][0:7]     update
set(0,2,0)     [1:9 3:2][0:7]         writing 0 removes
set(1,3,0)     [1:9 3:2][0:7]         nothing to remove
get(0,3) -> 2, get(1,1) -> 0           no change
A.add(B)       [1:9][0:7 1:1]         B is [3:-2][1:1], so 2 + (-2) vanishes
A.transpose()  [1:7][0:9][][0:2]      add did not change A
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SparseMatrix {
    struct Cell {
        int col;
        long long value;
        Cell* next;
    };
    int rowCount, colCount;
    vector<Cell> heads;  // one dummy cell for each row

    static Cell* append(Cell* tail, int col, long long value) {
        return tail->next = new Cell{col, value, nullptr};
    }

public:
    SparseMatrix(int rows, int cols) : rowCount(rows), colCount(cols), heads(rows, Cell{-1, 0, nullptr}) {}
    SparseMatrix(const SparseMatrix&) = delete;  // a plain copy would free the cells twice
    SparseMatrix(SparseMatrix&&) = default;      // moving hands over the rows
    ~SparseMatrix() {
        for (Cell& head : heads) {
            while (head.next) {
                Cell* gone = head.next;
                head.next = gone->next;
                delete gone;
            }
        }
    }

    void set(int r, int c, long long value) {
        Cell* prev = &heads[r];
        while (prev->next && prev->next->col < c) prev = prev->next;
        Cell* hit = prev->next && prev->next->col == c ? prev->next : nullptr;
        if (hit && value != 0) {
            hit->value = value;
        } else if (hit) {
            prev->next = hit->next;
            delete hit;
        } else if (value != 0) {
            prev->next = new Cell{c, value, prev->next};
        }
    }

    long long get(int r, int c) const {
        for (Cell* cell = heads[r].next; cell && cell->col <= c; cell = cell->next) {
            if (cell->col == c) return cell->value;
        }
        return 0;
    }

    SparseMatrix add(const SparseMatrix& other) const {
        SparseMatrix sum(rowCount, colCount);
        for (int r = 0; r < rowCount; r++) {
            Cell *a = heads[r].next, *b = other.heads[r].next, *tail = &sum.heads[r];
            while (a || b) {
                int col = !b || (a && a->col < b->col) ? a->col : b->col;
                long long value = 0;
                if (a && a->col == col) value += a->value, a = a->next;
                if (b && b->col == col) value += b->value, b = b->next;
                if (value != 0) tail = append(tail, col, value);
            }
        }
        return sum;
    }

    SparseMatrix transpose() const {
        SparseMatrix result(colCount, rowCount);
        vector<Cell*> tails;
        for (Cell& head : result.heads) tails.push_back(&head);
        for (int r = 0; r < rowCount; r++) {
            for (Cell* cell = heads[r].next; cell; cell = cell->next) {
                tails[cell->col] = append(tails[cell->col], r, cell->value);
            }
        }
        return result;
    }

    string show() const {
        string text;
        for (const Cell& head : heads) {
            text += "[";
            for (Cell* cell = head.next; cell; cell = cell->next) {
                if (cell != head.next) text += " ";
                text += to_string(cell->col) + ":" + to_string(cell->value);
            }
            text += "]";
        }
        return text;
    }

    bool valid() const {  // columns strictly increase, and no zero is stored
        for (const Cell& head : heads) {
            int last = -1;
            for (Cell* cell = head.next; cell; cell = cell->next) {
                if (cell->col <= last || cell->col >= colCount || cell->value == 0) return false;
                last = cell->col;
            }
        }
        return true;
    }
};

using Dense = vector<vector<long long>>;

void same(const SparseMatrix& m, const Dense& d) {
    assert(m.valid());
    for (int r = 0; r < (int)d.size(); r++) {
        for (int c = 0; c < (int)d[0].size(); c++) assert(m.get(r, c) == d[r][c]);
    }
}

int main() {
    SparseMatrix a(2, 4), b(2, 4);
    assert(a.show() == "[][]");
    a.set(0, 1, 5), a.set(0, 3, 2), a.set(1, 0, 7);
    assert(a.show() == "[1:5 3:2][0:7]");
    a.set(0, 2, 4);
    assert(a.show() == "[1:5 2:4 3:2][0:7]");
    a.set(0, 1, 9), a.set(0, 2, 0), a.set(1, 3, 0);
    assert(a.show() == "[1:9 3:2][0:7]" && a.get(0, 3) == 2 && a.get(1, 1) == 0);
    b.set(0, 3, -2), b.set(1, 1, 1);
    assert(a.add(b).show() == "[1:9][0:7 1:1]");
    assert(a.transpose().show() == "[1:7][0:9][][0:2]");

    mt19937 rng(14);  // random test against plain 2D arrays
    for (int round = 0; round < 200; round++) {
        SparseMatrix x(3, 4), y(3, 4);
        Dense dx(3, vector<long long>(4)), dy = dx;
        for (int i = 0; i < 30; i++) {
            int r = rng() % 3, c = rng() % 4, value = (int)(rng() % 5) - 2;
            (i % 2 ? dx : dy)[r][c] = value;
            (i % 2 ? x : y).set(r, c, value);
        }
        Dense sum = dx, flipped(4, vector<long long>(3));
        for (int r = 0; r < 3; r++) {
            for (int c = 0; c < 4; c++) sum[r][c] += dy[r][c], flipped[c][r] = dx[r][c];
        }
        same(x, dx), same(x.add(y), sum), same(x.transpose(), flipped);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `set` and `get` take O(entries in that row). With k stored entries, `add` takes O(rows + k_A + k_B) and `transpose` takes O(rows + cols + k). Space is O(rows + k) per matrix.

**Follow-up:** "Multiply A by B." For each value v of A at row r, column m, walk row m of B. For each value w in column c, add `v * w` to the total for (r, c). Keep the non-zero totals.

### P15. Flatten a Multilevel Doubly Linked List and Restore It (Classic, Hard)

**Problem:** A [doubly linked list](02-doubly-linked-list.md) node also has a `child` pointer: null, or the head of another such list, which may have children too. `flatten(head)` must relink all nodes into one list, each child list right after its parent and before the parent's old `next`. Later, `restore(head)` must bring back every `prev`, `next` and `child` exactly. Create no nodes and use O(1) extra space. While the list is flat, you may store anything in `child`. There are 0 to 100000 nodes and no cycles. Each child list has exactly one parent, and its head has a null `prev`.

**Example:**

```text
1 - 2 - 3
    |
    4 - 5
        |
        6 - 7

flatten gives 1, 2, 4, 5, 6, 7, 3
restore gives the picture again
```

**Pattern:** Linked list manipulation

**How to recognize it:** "Flatten" means **splice** (insert) each whole child list (recipe 4: split and rejoin). "Restore" is the harder clue: the flat list no longer shows where a child list ended, so you must write that down. "O(1) extra space" means the note must live in the nodes. One pointer is free: after the splice, the child's head is simply the parent's `next`.

**Brute force:** First save the three pointers of every node in a hash map, and write them back in `restore`. O(n) time on average, but O(n) extra space, which is not allowed.

**Key idea:** To flatten, walk the list. At a **parent** (a node with a child), find the last node of its child list, splice the list in, and store that **last node** in `child`. The walk goes on into the spliced nodes, so it meets deeper parents later.

To restore, undo the splices **newest first**. The splices happened in the order of the parents in the flat list, so walk backwards from the tail. When you reach a parent, all later splices are already undone. So the list looks exactly as it did right after this parent's splice, and the note tells you which arrows to change back.

The other order fails. In the example, if you undo node 2 first, then `5->next` is still 6, so 2 would get 6 as its `next` instead of 3.

**Dry run:** on the example. The last column follows `next` from node 1.

| Step | At node | Action | Its `child` becomes | List |
|---|---|---|---|---|
| flatten | 2 | splice in 4, 5 | 5 (a note) | 1 2 4 5 3 |
| flatten | 5 | splice in 6, 7 | 7 (a note) | 1 2 4 5 6 7 3 |
| restore | 5 | cut out 6 to 7 | 6 (original) | 1 2 4 5 3 |
| restore | 2 | cut out 4 to 5 | 4 (original) | 1 2 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int val;
    Node* prev = nullptr;
    Node* next = nullptr;
    Node* child = nullptr;
    Node(int v) : val(v) {}
};

class Solution {
public:
    void flatten(Node* head) {
        for (Node* node = head; node; node = node->next) {
            if (!node->child) continue;
            Node* first = node->child;
            Node* last = first;
            while (last->next) last = last->next;
            last->next = node->next;
            if (last->next) last->next->prev = last;
            node->next = first;
            first->prev = node;
            node->child = last;  // the note: where this child list ended
        }
    }

    void restore(Node* head) {
        Node* node = head;
        while (node && node->next) node = node->next;
        for (; node; node = node->prev) {  // newest splice first
            if (!node->child) continue;
            Node* first = node->next;
            Node* last = node->child;
            node->next = last->next;
            if (node->next) node->next->prev = node;
            last->next = nullptr;
            first->prev = nullptr;
            node->child = first;
        }
    }
};

using Links = vector<array<Node*, 3>>;

Links snapshot(const vector<Node*>& all) {
    Links links;
    for (Node* n : all) links.push_back({n->prev, n->next, n->child});
    return links;
}

void join(const vector<Node*>& level) {
    for (int i = 1; i < (int)level.size(); i++) {
        level[i - 1]->next = level[i];
        level[i]->prev = level[i - 1];
    }
}

vector<int> flatValues(Node* head) {
    vector<int> out;
    for (Node* n = head; n; n = n->next) {
        assert(!n->next || n->next->prev == n);
        out.push_back(n->val);
    }
    return out;
}

void check(const vector<Node*>& all, const vector<int>& expected) {
    Node* head = all.empty() ? nullptr : all[0];
    Links before = snapshot(all);
    Solution s;
    s.flatten(head);
    assert(flatValues(head) == expected);
    s.restore(head);
    assert(snapshot(all) == before);
}

int main() {
    vector<Node*> a;
    for (int v = 1; v <= 7; v++) a.push_back(new Node(v));
    join({a[0], a[1], a[2]});
    join({a[3], a[4]});
    join({a[5], a[6]});
    a[1]->child = a[3];
    a[4]->child = a[5];
    check(a, {1, 2, 4, 5, 6, 7, 3});
    check({}, {});

    vector<Node*> chain{new Node(1), new Node(2), new Node(3)};  // each is the child of the one before
    chain[0]->child = chain[1];
    chain[1]->child = chain[2];
    check(chain, {1, 2, 3});

    for (Node* n : a) delete n;
    for (Node* n : chain) delete n;
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for each function. `flatten` walks each child list once to find its end, at most n steps in total. `restore` walks to the tail and back. O(1) extra space, with no recursion.

**Follow-up:** "What if `child` must be null in the flat list, as in LeetCode 430 (flatten only, solved in [Doubly Linked List](02-doubly-linked-list.md))?" Push each pair (parent, last child node) on a stack, and pop the pairs in `restore`. That takes O(c) space for c child lists.

### P16. Minimum Pair Removal to Sort Array II ([LeetCode 3510](https://leetcode.com/problems/minimum-pair-removal-to-sort-array-ii/), Hard)

**Problem:** One operation picks the neighbouring pair with the smallest sum (the leftmost one on a tie) and replaces both numbers with that sum. Count the operations until the array is non-decreasing (no number drops below the one before). There are 1 to 100000 numbers, each from -10^9 to 10^9.

**Example:** `[5,2,3,1]` gives `2`: it becomes `[5,2,4]`, then `[5,6]`.

**Pattern:** Linked list manipulation, Heap simulation, Lazy deletion

**How to recognize it:** "Replace a neighbouring pair" removes elements from the middle, and new neighbours meet: that is a linked list (recipe 4: cut a node out and rejoin). "Smallest sum, leftmost on a tie", again and again while sums change, asks for a [heap](../07-trees/11-heap-from-zero.md) ordered by (sum, index). "Minimum number of operations" is a trap: the rule leaves no choice, so you only simulate.

**Brute force:** In each round, scan a `vector` to see if it is sorted, find the best pair and erase one element. A round costs O(n) and there are up to n - 1 rounds: O(n^2), on the order of 10^10 steps. That passes [version I](https://leetcode.com/problems/minimum-pair-removal-to-sort-array-i/), with at most 50 numbers, but not this one.

**Key idea:** Keep three things up to date.

1. A doubly linked list stored as two index arrays, `prevOf` and `nextOf` (-1 means none). The merged number stays at the left index, so a smaller index still means further left.
2. A min-heap (it gives the smallest entry first) of entries (sum, left index), so ties go to the left. A merge changes up to two other pairs. Push their new sums and leave the old entries inside. A popped entry is **stale** if its node is gone, has no right neighbour, or the two numbers no longer give that sum. Skip it (**lazy deletion**). Every current pair has an entry with its current sum, so the first entry that is not stale is the right pair.
3. `drops`, the number of neighbouring pairs with left > right. The array is sorted exactly when `drops` is 0. A merge of nodes i and j, between h and k, touches only the pairs (h,i), (i,j) and (j,k). Subtract those, then add (h,i) and (i,k).

**Dry run:** on `[5,2,3,1]`. At the start `drops` is 2, and the heap holds (7,0), (5,1), (4,2).

| Popped | Stale? | Pushed | List after | `drops` |
|---|---|---|---|---|
| (4,2) | no: 3 + 1 = 4 | (6,1) | 5, 2, 4 | 1 |
| (5,1) | yes: 2 + 4 = 6 | none | 5, 2, 4 | 1 |
| (6,1) | no: 2 + 4 = 6 | (11,0) | 5, 6 | 0 |

Two entries were not stale, so the answer is 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumPairRemoval(vector<int>& nums) {
        int n = nums.size();
        vector<long long> value(nums.begin(), nums.end());  // sums can reach 10^14
        vector<int> prevOf(n), nextOf(n);
        vector<bool> gone(n, false);
        using Entry = pair<long long, int>;  // (sum, left index)
        priority_queue<Entry, vector<Entry>, greater<Entry>> heap;
        auto isDrop = [&](int a, int b) { return a >= 0 && b >= 0 && value[a] > value[b]; };
        int drops = 0;
        for (int i = 0; i < n; i++) {
            prevOf[i] = i - 1;
            nextOf[i] = i + 1 < n ? i + 1 : -1;
            if (i + 1 < n) {
                heap.push({value[i] + value[i + 1], i});
                drops += isDrop(i, i + 1);
            }
        }
        int operations = 0;
        while (drops > 0) {
            auto [sum, i] = heap.top();
            heap.pop();
            int j = nextOf[i];
            if (gone[i] || j < 0 || value[i] + value[j] != sum) continue;  // stale
            int h = prevOf[i], k = nextOf[j];
            drops -= isDrop(h, i) + isDrop(i, j) + isDrop(j, k);  // read the old values
            value[i] = sum;
            gone[j] = true;
            nextOf[i] = k;
            if (k >= 0) prevOf[k] = i;
            drops += isDrop(h, i) + isDrop(i, k);
            if (h >= 0) heap.push({value[h] + sum, h});
            if (k >= 0) heap.push({sum + value[k], i});
            operations++;
        }
        return operations;
    }
};

int main() {
    Solution s;
    auto run = [&](vector<int> nums) { return s.minimumPairRemoval(nums); };
    assert(run({5, 2, 3, 1}) == 2);
    assert(run({7}) == 0);
    assert(run({1, 2, 2}) == 0);     // equal neighbours are allowed
    assert(run({1, 2, 1, 2}) == 2);  // three tied pairs: taking the rightmost would give 1
    assert(run({0, -1000000000, -1000000000, -1000000000}) == 3);  // a sum leaves the int range
    vector<int> large(100000, 0);
    large[0] = 1;  // every zero must be merged away, then the 1
    assert(run(large) == 99999);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time. There are at most n - 1 merges, and each pushes at most two entries, so fewer than 3n entries ever enter the heap. Each push or pop costs O(log n). O(n) space.

**Edge cases:** one number; equal neighbours; two negatives, whose sum is below both; sums beyond `int`.

**Follow-up:** "Can you avoid stale entries?" Use a `set` of (sum, index). Before a merge, erase the old entries of the pairs that change. The bound stays O(n log n).

## Common pitfalls

1. **Leaving a chain open.** The last node keeps its old arrow. Set `tail->next = nullptr`, or you may create a cycle.
2. **Losing a head.** `a->next = b;` destroys the old value of `a->next`. Save it first if you still need that part.
3. **`k % n` on an empty list.** `n` is 0 and the program crashes. Return early.
4. **Stopping one node too late.** To cut, stand on the node **before** the block. Test the loop count on 3 nodes.
5. **Keying a map by value.** Two nodes may hold the same value. Use `unordered_map<ListNode*, ...>` when you mean the node.
6. **Bad middle split in merge sort.** With `fast = head` in the loop of P11, two nodes split into 2 + 0, and the recursion never ends. Start with `fast = head->next`.
7. **Turning the list into a number.** Even `long long` cannot hold every 19-digit number. Work digit by digit.

## Practice list

- [ ] [Delete Nodes From Linked List Present in Array](https://leetcode.com/problems/delete-nodes-from-linked-list-present-in-array/) (LeetCode 3217, Medium): a hash set and a dummy node.
- [ ] [Insertion Sort List](https://leetcode.com/problems/insertion-sort-list/) (LeetCode 147, Medium): grow a sorted chain behind a dummy.
- [ ] [Remove Nodes From Linked List](https://leetcode.com/problems/remove-nodes-from-linked-list/) (LeetCode 2487, Medium): reverse, keep a running maximum, reverse back.
- [ ] [Add Two Polynomials Represented as Linked Lists](https://leetcode.com/problems/add-two-polynomials-represented-as-linked-lists/) (LeetCode 1634, Medium, Premium): P8 on LeetCode's node type.
- [ ] [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) (LeetCode 23, Hard): merge in pairs, as in P13.

## Interview questions

<details>
<summary><strong>Q1. Why does a dummy node help?</strong></summary>

Many operations change the `next` of the previous node, and the head has no previous node. The dummy gives it one, so the head needs no special code. I return `dummy.next`.

</details>

<details>
<summary><strong>Q2. How do you copy a list with random pointers using O(1) extra space?</strong></summary>

I insert each copy right after its original. Then the copy of any node x is `x->next`, so I set each copy's random to `x->random->next` when `x->random` is not null. Finally I separate the two lists and restore the original. It is O(n) time, but it changes the input while it runs.

</details>

<details>
<summary><strong>Q3. Why is merge sort the usual choice for linked lists?</strong></summary>

Merging only walks forward and relinks, so it needs no index access and no extra array. It is O(n log n) in the worst case, while [quick sort](../04-sorting-searching/03-quick-sort-and-quickselect.md) can reach O(n^2). The bottom-up version uses O(1) extra space.

</details>

<details>
<summary><strong>Q4. In the zero-sum problem, why do you keep the last node for each prefix sum?</strong></summary>

Jumping from a point to the last point with the same prefix sum removes a zero-sum block. That sum then never appears again. So the final list has no two equal prefix sums, which means no zero-sum run is left.

</details>
