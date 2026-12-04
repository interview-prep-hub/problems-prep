# Advanced Heaps

> **Level:** Expert · **Priority:** T3 · **Time:** 180 min · **Read first:** [Heaps and priority queues from zero](11-heap-from-zero.md), [Amortized analysis](../00-start-here/07-amortized-analysis.md) · **Next:** [Trie](13-trie.md)

A binary heap is slow at joining two heaps. This chapter teaches heaps that **merge** fast.

## Quick revision

- A **mergeable heap** supports `push`, `top`, `pop` and `merge`. All code here is a min-heap.
- **Merging two binary heaps** by rebuilding costs O(n), where n is the total size.
- **Leftist heap:** a binary tree with a short right path. Merge walks only right paths: O(log n).
- **Skew heap:** no stored lengths, always swap the children. O(log n) amortized.
- **Pairing heap:** any number of children. `merge` is O(1). `pop` is O(log n) amortized.
- **Binomial heap:** at most one tree of each size 1, 2, 4, 8... Merge is binary addition: O(log n).
- **Fibonacci heap:** lazy, tidies up in `pop`. `decreaseKey` is O(1) amortized.
- **Amortized** cost: the worst total of a sequence, shared among its operations.
- A **handle** points to one item. `decreaseKey` and `erase` need it.
- **Smallest and largest:** `std::multiset`, interval heap or symmetric min-max heap.
- **Radix heap:** non-negative integer keys, never pushed below the last popped one.

## How to recognize it

1. Do you need the smallest (or largest) item again and again while items arrive?
2. Do you need to **merge** two such collections, or to **lower or remove** an item inside one?
3. Are simple tricks not enough? (Move the smaller `priority_queue` into the larger one, or push a new copy and skip the old one.)

Three times yes means an advanced heap. Usually answer 3 is no: code the trick and **name** the better structure.

| Words in the problem | What they tell you |
|---|---|
| "merge two priority queues in O(log n)" | Leftist or binomial heap (skew, if amortized is fine) |
| "bound every single operation" | Leftist or binomial. The others can have slow single calls |
| "merge and lower priorities, fast in practice" | Pairing heap |
| "keep the old versions" | Leftist heap that copies the O(log n) nodes it would change |
| "groups join, and each group removes its minimum" | [Union-find](../08-graphs/07-union-find.md) with one mergeable heap per group |
| "each tree node needs the largest values in its subtree" | One heap per node, merged into the parent |
| "O(E + V log V)" for Dijkstra or Prim | Fibonacci heap: E updates at O(1) amortized, V pops at O(log V), amortized |
| "remove both the smallest and the largest" | Double-ended priority queue (section 8) |
| "integer keys, extracted values never decrease" | Radix heap (section 9) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Only `push`, `top` and `pop` | [`std::priority_queue`](11-heap-from-zero.md) | Shorter, and less memory. |
| "merge k sorted lists" | [K-way merge](../05-core-patterns/16-k-way-merge.md) | You merge lists, not heaps. |
| "median of a stream" | [Two heaps](../05-core-patterns/15-two-heaps.md) | Items move one at a time. |
| Find a value, or the next larger value | [Ordered set](../05-core-patterns/19-ordered-set-patterns.md) | A heap cannot search. |
| Dijkstra in a normal interview | [Dijkstra with `priority_queue`](../08-graphs/08-dijkstra.md) | Skipping old entries is enough. |

## 1. The idea in plain English

Two hospital desks keep waiting lists, most urgent first. If one closes, hanging one list under the other beats writing a new one.

A binary heap lives in an array with a fixed shape. To merge two, you rebuild in O(n) or push items across one by one. Mergeable heaps use **pointers**. They keep **heap order**: a child is never smaller than its parent, so the smallest key is at a root.

```text
A holds {3, 8, 10}    B holds {5, 7}    A.merge(B): A holds all five, B is empty
```

## 2. Leftist heap

The **null path length** (npl) of a node is the number of nodes on the shortest way from it down to a missing child. A missing node has npl 0, and a leaf has npl 1.

**Leftist rule:** at every node, `npl(left) >= npl(right)`. So `npl(node) = npl(right) + 1`.

**Why the right path is short.** Count a node and everything below it. With npl r, that is at least 2^r - 1 nodes. It is true for r = 1. For larger r, both children have npl at least r - 1, so the count is at least 1 + 2 * (2^(r-1) - 1) = 2^r - 1. So in a heap of n nodes, the right path has at most log2(n + 1) nodes.

**Merge** (`meld` in the code): the smaller root wins. Merge its right child with the other heap, swap its children if the rule broke, and update npl.

State after each operation, written as `key(left,right)`, where `-` is a missing child:

```text
A.push 3, 10, 8   3, then 3(10,-), then 3(10,8)
B.push 5, 7       5, then 5(7,-)
A.merge(B)        3(5(7,8),10)       B is empty
A.pop()           5(7,8(10,-))       top() is now 5
```

In that merge, 3 beats 5, so 8 (the right child of 3) is merged with the heap at 5. There 5 beats 8, and 8 fills the missing right child. Back at 3, npl(10) = 1 but npl(5) = 2, so swap:

```text
    3                 3
   / \     swap      / \
 10   5    ----->   5   10
     / \           / \
    7   8         7   8
```

With `merge`, `push(x)` merges with a one-node heap, and `pop()` merges the two children of the removed root.

## 3. Skew heap

A **skew heap** drops npl. In the `meld` of [P1](#p1-leftist-heap-classic-medium), delete the npl line and make the swap unconditional: `swap(a->left, a->right);`. The swap moves the merged path left, away from the next merge.

The same pushes give `A = 3(8,10)` and `B = 5(7,-)`. Their merge gives `3(5(10,7),8)`.

This makes `meld`, `push` and `pop` O(log n) **amortized**. One call can still take O(n), with recursion that deep.

## 4. Pairing heap

A **pairing heap** is one tree in heap order. A node may have **any number of children**.

- **merge:** compare the two roots. The larger one becomes the first child of the smaller one.
- **pop:** remove the root. Pass 1: merge its children in pairs, left to right. Pass 2: merge the results into one, right to left.
- **decreaseKey:** cut the node out with its subtree, lower the key, and merge it with the root.
- **erase:** cut the node out, combine its children in two passes, merge the result with the root.

State after each operation, written as `key[children, first to last]`:

```text
push 5, 3, 8        5, then 3[5], then 3[8,5]
push 4, 9, 7        3[4,8,5], then 3[9,4,8,5], then 3[7,9,4,8,5]
pop()               pass 1: 7[9]   4[8]   5
                    pass 2: 4[8] + 5 = 4[5,8],  then 7[9] + 4[5,8] = 4[7[9],5,8]
decreaseKey 8 -> 2  2[4[7[9],5]]
erase 7             2[9,4[5]]
merge with {1}      1[2[9,4[5]]]
```

Pass 1 halves the number of trees before pass 2 chains them. A longer proof shows that this makes `pop` O(log n) amortized. **decreaseKey** does O(1) work, but can make later pops cost more. Its exact amortized cost is an open question: more than constant, less than order log n.

## 5. Binomial heap

A **binomial tree** of order k, written B_k, is made from two trees of order k - 1: one root becomes a child of the other.

```text
B0    B1    B2         B3
o     o       o           o
      |      / \        / | \
      o     o   o      o  o  o
                |         |  | \
                o         o  o  o
                                |
                                o
```

B_k has 2^k nodes. Its root has k children: B0 to B_(k-1).

A **binomial heap** is a list of binomial trees in heap order, with **at most one tree of each order**. So n items use the trees that match the 1 bits of n.

**Merge is binary addition.** Go from order 0 upward. To **link** two trees of order k, put the larger root under the smaller one. The result has order k + 1: it is the **carry**. With three trees of one order, keep one and link the other two.

```text
A.push 7, 2, 9, 4, 6   B0=7, then B1=2[7], then B0=9 B1=2[7],
                       then B2=2[7,4[9]], then B0=6 B2=2[7,4[9]]
B.push 8, 3, 5         B0=8, then B1=3[8], then B0=5 B1=3[8]
```

A holds 5 items (101) and B holds 3 (011):

| Order | From A | From B | Carry in | Stays | Carry out |
|---|---|---|---|---|---|
| 0 | `6` | `5` | none | none | `5[6]` |
| 1 | none | `3[8]` | `5[6]` | none | `3[8,5[6]]` |
| 2 | `2[7,4[9]]` | none | `3[8,5[6]]` | none | `2[7,4[9],3[8,5[6]]]` |
| 3 | none | none | the tree above | that tree | none |

Later operations:

```text
A.merge(B)          B3=2[7,4[9],3[8,5[6]]]              8 items = 1000
pop()               B0=7  B1=4[9]  B2=3[8,5[6]]         7 items = 111
push 1              B3=1[7,4[9],3[8,5[6]]]
decreaseKey 6 -> 0  B3=0[7,4[9],1[8,3[5]]]
erase 3             B0=7  B1=4[9]  B2=0[8,1[5]]
```

**pop** removes the smallest root and adds its children back. **decreaseKey** swaps the key upward. **erase** swaps it up to the root of its tree and removes that root. Keys move between nodes, so the handle is an `Item` that knows its node.

## 6. Fibonacci heap

A **Fibonacci heap** is a set of trees in heap order, with a pointer to the smallest root. It is **lazy**: it delays work until `pop`.

- **push** and **merge** only extend the root list.
- **pop** moves the children of the smallest root to the root list. Then it **consolidates**: while two roots have the same **degree** (number of children), it links them.
- **decreaseKey:** if the node is now smaller than its parent, cut it and make it a root.
- **Cascading cut:** a non-root node that loses a first child gets a **mark**. If it loses a second one, it is cut too. Then its parent is checked in the same way.

Push 10, 20, ..., 90. That gives nine roots. `pop()` removes 10 and links the other eight into one tree:

```text
          20
       /   |   \
     30   40    60
           |   /  \
          50  70   80
                    |
                    90
```

State after each later operation. `*` is a mark. The order of roots and children has no meaning.

```text
decreaseKey 90 -> 15  15   20[30, 40[50], 60[70, 80*]]
decreaseKey 70 -> 12  12   15   20[30, 40[50], 60*[80*]]
decreaseKey 80 -> 11  11   12   15   60   20[30, 40[50]]      80 is cut, then 60 too
pop()                 12   15[60]   20[30, 40[50]]
erase 40              12[50]   15[60, 20[30]]
merge with {5}        5   12[50]   15[60, 20[30]]
```

`erase(x)` cuts `x` to the root list, treats it as the minimum, and pops it.

### Why cut a second child?

`pop` is cheap only if degrees stay small. Number the children of a node from oldest to newest. When child i was linked, the parent had at least i - 1 children, and both had the same degree. Since then the child has lost at most one child, so its degree is at least i - 2. It follows that a node of degree k, with everything below it, counts at least F(k+2) nodes. The **Fibonacci numbers** F(1), F(2), ... are 1, 1, 2, 3, 5... They grow exponentially, so every degree is O(log n).

### The amortized bounds

A **potential** is a saved-up budget. Here it is `t + 2m`: t roots and m marked nodes. Amortized cost = real work + change in potential.

| Operation | Real work | Change in potential | Amortized |
|---|---|---|---|
| `push`, `merge` | O(1) | +1 for push, 0 for merge | O(1) |
| `decreaseKey` with c cuts | O(c) | at most 4 - c: c new roots, at least c - 1 marks removed, at most 1 added | O(1) |
| `pop` | O(t + log n) | the t old roots become O(log n) roots | O(log n) |

## 7. Comparison table

"am." means amortized.

| Operation | Binary | Leftist | Skew | Binomial | Pairing | Fibonacci |
|---|---|---|---|---|---|---|
| `push` | O(log n) | O(log n) | O(log n) am. | O(log n), O(1) am. | O(1) | O(1) |
| `top` | O(1) | O(1) | O(1) | O(log n), O(1) if cached | O(1) | O(1) |
| `pop` | O(log n) | O(log n) | O(log n) am. | O(log n) | O(log n) am. | O(log n) am. |
| `merge` | O(n) | O(log n) | O(log n) am. | O(log n) | O(1) | O(1) |
| `decreaseKey` | O(log n) | O(log n) with parent pointers | rarely offered | O(log n) | below O(log n) am. | O(1) am. |

`std::priority_queue` has no fast merge and no `decreaseKey`. GCC ships a non-standard pairing heap in `<ext/pb_ds/priority_queue.hpp>`, with `join` and `modify`.

## 8. Double-ended priority queues

A **double-ended priority queue** removes both the smallest and the largest item. `std::multiset` does this. The two heaps below use one array: O(log n) updates and O(1) reads of both ends.

**Interval heap.** Each node of a complete binary tree holds **two** keys, `[low, high]` (the last node may hold one). Every child interval lies **inside** its parent's interval. So the root holds the minimum and the maximum.

```text
         [2,30]
        /      \       insert 1: a new node under [4,20].
    [4,20]    [3,25]   1 climbs the low ends. Result: root
    /                  [1,30], then [2,20], new node [4]
 [8,9]
```

A new key joins a one-key last node, or starts a new node. A key below its parent's interval climbs the low ends, one above it climbs the high ends. To pop the minimum, move a key from the last node into its place and sift it down the low ends, keeping low <= high. The maximum mirrors this.

**Symmetric min-max heap.** A complete binary tree with an **empty** root. Every other node holds one key. For each node, among all keys **below** it, its left child is the smallest and its right child is the largest.

```text
          ( )
        /     \
       2       30       insert 1: it enters under 20, swaps with 4
     /   \    /   \     (the left child of its grandparent),
    4    20  3     25   and one level up swaps with 2
   / \
  8   9
```

To insert, use the next free place and order the sibling pair. Then, while the key is below the left child (or above the right child) of its grandparent, swap them.

## 9. Radix heap

A **radix heap** is a min-queue for non-negative integers with one condition: **a pushed key is never smaller than the last popped key**. Dijkstra with non-negative integer weights obeys it.

Let `last` be the last popped key (at first 0). Bucket 0 holds keys equal to `last`. Bucket i holds keys whose highest bit that differs from `last` is bit i - 1 (bit 0 is the lowest).

```text
push 5, 6, 9   last=0   bucket3: 5, 6    bucket4: 9
pop() -> 5     last=5   bucket2: 6       bucket4: 9
pop() -> 6     last=6                    bucket4: 9
pop() -> 9     last=9
```

`pop` takes from bucket 0. If it is empty, make the smallest key of the first non-empty bucket the new `last`, and share that bucket out again. Each of its keys moves to a **lower** bucket, and higher buckets stay correct. So a key moves at most about log2 C times, where C is the largest key. Charge those moves to its `push`: `push` and `pop` are O(log C) amortized.

## 10. Solved problems

### P1. Leftist heap (Classic, Medium)

**Problem:** Build a min-heap of integers with `push`, `top`, `pop` and a `merge` that takes O(log n) in the worst case.

**Example:** merge `{3, 8, 10}` and `{5, 7}`: `top()` is 3, then 5 after a `pop()`.

**Pattern:** Data structure implementation

**How to recognize it:** "Merge two heaps" plus a worst-case O(log n) bound.

**Key idea:** Keep the right path short, and do all merging there.

**Dry run:** see [section 2](#2-leftist-heap).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class LeftistHeap {
    struct Node {
        int key;
        int npl = 1;  // nodes on the shortest way down to a missing child
        Node *left = nullptr, *right = nullptr;
    };
    Node* root = nullptr;
    int count = 0;

    static int nplOf(const Node* n) { return n ? n->npl : 0; }
    static Node* meld(Node* a, Node* b) {
        if (!a) return b;
        if (!b) return a;
        if (b->key < a->key) swap(a, b);  // the smaller root stays on top
        a->right = meld(a->right, b);
        if (nplOf(a->left) < nplOf(a->right)) swap(a->left, a->right);
        a->npl = nplOf(a->right) + 1;
        return a;
    }
    // Checks all rules and returns the number of nodes.
    static int check(const Node* n) {
        if (!n) return 0;
        for (const Node* c : {n->left, n->right}) assert(!c || c->key >= n->key);
        assert(nplOf(n->left) >= nplOf(n->right) && n->npl == nplOf(n->right) + 1);
        return 1 + check(n->left) + check(n->right);
    }

public:
    LeftistHeap() = default;
    LeftistHeap(LeftistHeap&&) = delete;  // also forbids copies, which would free nodes twice
    ~LeftistHeap() { while (root) pop(); }

    int size() const { return count; }
    int top() const { assert(root); return root->key; }
    void push(int key) { root = meld(root, new Node{key}); count++; }
    void pop() {
        assert(root);
        Node* old = root;
        root = meld(old->left, old->right);
        delete old;
        count--;
    }
    void merge(LeftistHeap& other) {  // other becomes empty
        if (&other == this) return;
        root = meld(root, other.root);
        count += other.count;
        other.root = nullptr;
        other.count = 0;
    }
    void validate() const { assert(check(root) == count); }
};

int main() {
    LeftistHeap a, b;  // section 2
    for (int x : {3, 10, 8}) a.push(x);
    for (int x : {5, 7}) b.push(x);
    a.merge(b);
    assert(a.top() == 3 && a.size() == 5 && b.size() == 0);
    a.pop();
    assert(a.top() == 5);

    b.merge(b);  // edge cases: empty heap, self-merge
    b.merge(a);
    assert(b.size() == 4 && a.size() == 0);

    LeftistHeap sorted;  // tricky: decreasing keys build one long LEFT path
    for (int i = 3000; i > 0; i--) sorted.push(i);
    sorted.validate();

    mt19937 rng(1);  // random test against std::multiset
    LeftistHeap heap[2];
    multiset<int> model[2];
    for (int step = 0; step < 4000; step++) {
        int s = rng() % 2, op = rng() % 10;
        if (op < 5) {
            int key = rng() % 100;
            heap[s].push(key);
            model[s].insert(key);
        } else if (op < 9 && !model[s].empty()) {
            assert(heap[s].top() == *model[s].begin());
            heap[s].pop();
            model[s].erase(model[s].begin());
        } else if (op == 9) {
            heap[s].merge(heap[1 - s]);
            model[s].merge(model[1 - s]);
        }
        heap[s].validate();
        assert(heap[s].size() == (int)model[s].size());
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `push`, `pop` and `merge` are O(log n): they walk right paths. `top` is O(1). Space is O(n), with O(log n) recursion.

### P2. Pairing heap (Classic, Hard)

**Problem:** Build a mergeable min-heap that can also lower or erase any item through its handle. Amortized bounds are fine.

**Example:** push 5, 3, 8, 4, 9, 7, `pop()`, lower 8 to 2: `top()` is 2.

**Pattern:** Data structure implementation

**How to recognize it:** `merge` and `decreaseKey` together, amortized bounds accepted.

**Key idea:** Link two roots. Each node stores `prev`, so it can be cut out in O(1).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class PairingHeap {
public:
    struct Node {
        int key;
        Node* child = nullptr;  // first child
        Node* next = nullptr;   // next sibling
        Node* prev = nullptr;   // previous sibling, or the parent for a first child
    };

private:
    Node* root = nullptr;
    int count = 0;

    // The larger root becomes the first child of the smaller one.
    static Node* meld(Node* a, Node* b) {
        if (!a) return b;
        if (!b) return a;
        if (b->key < a->key) swap(a, b);
        b->prev = a;
        b->next = a->child;
        if (a->child) a->child->prev = b;
        a->child = b;
        return a;
    }
    // Loops, not recursion: one node can have n - 1 children.
    static Node* mergePairs(Node* first) {
        vector<Node*> pairs;
        while (first) {  // pass 1: meld neighbours, left to right
            Node *a = first, *b = a->next;
            first = b ? b->next : nullptr;
            a->prev = a->next = nullptr;
            if (b) b->prev = b->next = nullptr;
            pairs.push_back(meld(a, b));
        }
        Node* result = nullptr;  // pass 2: meld the pairs, right to left
        for (int i = (int)pairs.size() - 1; i >= 0; i--) result = meld(pairs[i], result);
        return result;
    }
    static void cut(Node* x) {  // detach x and its subtree; x is not the root
        if (x->prev->child == x) x->prev->child = x->next;
        else x->prev->next = x->next;
        if (x->next) x->next->prev = x->prev;
        x->prev = x->next = nullptr;
    }

    static int check(const Node* n) {  // returns the number of nodes
        int total = 1;
        for (const Node *c = n->child, *before = n; c; before = c, c = c->next) {
            assert(c->prev == before && c->key >= n->key);
            total += check(c);
        }
        return total;
    }

public:
    PairingHeap() = default;
    PairingHeap(PairingHeap&&) = delete;
    ~PairingHeap() { while (root) pop(); }

    int size() const { return count; }
    int top() const { assert(root); return root->key; }
    Node* push(int key) {  // returns the handle
        Node* x = new Node{key};
        root = meld(root, x);
        count++;
        return x;
    }
    void pop() {
        assert(root);
        Node* old = root;
        root = mergePairs(old->child);
        delete old;
        count--;
    }
    void merge(PairingHeap& other) {  // other becomes empty
        if (&other == this) return;
        root = meld(root, other.root);
        count += other.count;
        other.root = nullptr;
        other.count = 0;
    }
    void decreaseKey(Node* x, int key) {
        assert(key <= x->key);
        x->key = key;
        if (x == root) return;
        cut(x);
        root = meld(root, x);
    }
    void erase(Node* x) {
        if (x == root) { pop(); return; }
        cut(x);
        root = meld(root, mergePairs(x->child));
        delete x;
        count--;
    }
    void validate() const { assert((root ? check(root) : 0) == count); }
};

int main() {
    PairingHeap h;  // section 4
    map<int, PairingHeap::Node*> at;
    for (int x : {5, 3, 8, 4, 9, 7}) at[x] = h.push(x);
    h.pop();
    assert(h.top() == 4);
    h.decreaseKey(at[8], 2);
    assert(h.top() == 2);
    h.erase(at[7]);  // an inner node that has a child
    h.validate();
    for (int key : {2, 4, 5, 9}) { assert(h.top() == key); h.pop(); }
    assert(h.size() == 0);  // empty again

    // Random test with unique keys.
    mt19937 rng(2);
    PairingHeap p;
    map<int, PairingHeap::Node*> m;
    for (int step = 0, id = 0; step < 4000; step++) {
        int op = rng() % 8;
        if (op < 3) {
            PairingHeap other;
            for (int i = rng() % 4; i >= 0; i--) {
                int key = (int)(rng() % 1000) * 10000 + id++;
                m[key] = other.push(key);
            }
            p.merge(other);
        } else if (!m.empty()) {
            auto [key, x] = *(op < 5 ? m.begin() : next(m.begin(), rng() % m.size()));
            m.erase(key);
            if (op < 5) p.pop();
            if (op == 5) p.erase(x);
            if (op > 5) {
                int low = key - (int)(rng() % 500) * 10000;
                p.decreaseKey(x, low);
                m[low] = x;
            }
        }
        p.validate();
        assert(p.size() == (int)m.size() && (m.empty() || p.top() == m.begin()->first));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `push`, `merge` and `top` are O(1). `pop` and `erase` are O(log n) amortized, O(n) worst case. `decreaseKey` does O(1) work (section 4). Space is O(n).

### P3. Binomial heap (Classic, Hard)

**Problem:** Build a binomial heap with `push`, `top`, `pop`, `merge`, `decreaseKey` and `erase`, each in worst-case O(log n).

**Example:** merging `{7, 2, 9, 4, 6}` and `{8, 3, 5}` gives one tree, with `top()` 2.

**Pattern:** Data structure implementation

**How to recognize it:** Binomial trees, or `merge` and `decreaseKey` in worst-case O(log n).

**Key idea:** `roots[k]` holds the tree of order k, so `push`, `pop` and `merge` are all binary addition.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class BinomialHeap {
    struct Node;

public:
    struct Item { int key; Node* node; };

private:
    struct Node {
        Item* item;
        Node* parent = nullptr;
        vector<Node*> kids = {};  // kids[i] is the root of a tree of order i
    };
    vector<Node*> roots;
    int count = 0;

    static Node* link(Node* a, Node* b) {
        if (b->item->key < a->item->key) swap(a, b);
        b->parent = a;
        a->kids.push_back(b);
        return a;
    }
    void addTrees(const vector<Node*>& other) {  // binary addition
        Node* carry = nullptr;
        for (int k = 0; k < (int)other.size() || carry; k++) {
            if (k == (int)roots.size()) roots.push_back(nullptr);
            vector<Node*> here;  // the trees of order k: at most three
            for (Node* t : {roots[k], k < (int)other.size() ? other[k] : nullptr, carry})
                if (t) here.push_back(t);
            roots[k] = carry = nullptr;
            if (here.size() % 2 == 1) { roots[k] = here.back(); here.pop_back(); }
            if (!here.empty()) carry = link(here[0], here[1]);
        }
    }
    int minOrder() const {
        int best = -1;
        for (int k = 0; k < (int)roots.size(); k++)
            if (roots[k] && (best < 0 || roots[k]->item->key < roots[best]->item->key)) best = k;
        assert(best >= 0);  // the heap must not be empty
        return best;
    }
    static void swapUp(Node* n) {  // move the item of n into the parent node
        swap(n->item, n->parent->item);
        n->item->node = n;
        n->parent->item->node = n->parent;
    }
    void removeRoot(int k) {
        Node* r = roots[k];
        roots[k] = nullptr;
        for (Node* c : r->kids) c->parent = nullptr;
        addTrees(r->kids);  // the children already form a binomial heap
        delete r->item;
        delete r;
        count--;
        while (!roots.empty() && !roots.back()) roots.pop_back();
    }
    static int check(const Node* n) {
        assert(n->item->node == n);
        int total = 1;
        for (int i = 0; i < (int)n->kids.size(); i++) {
            const Node* c = n->kids[i];
            assert(c->parent == n && (int)c->kids.size() == i && c->item->key >= n->item->key);
            total += check(c);
        }
        assert(total == 1 << n->kids.size());
        return total;
    }

public:
    BinomialHeap() = default;
    BinomialHeap(BinomialHeap&&) = delete;
    ~BinomialHeap() { while (count > 0) pop(); }

    int size() const { return count; }
    int top() const { return roots[minOrder()]->item->key; }
    Item* push(int key) {
        Item* x = new Item{key, nullptr};
        x->node = new Node{x};
        addTrees({x->node});
        count++;
        return x;
    }
    void pop() { removeRoot(minOrder()); }
    void merge(BinomialHeap& other) {
        if (&other == this) return;
        addTrees(other.roots);
        count += other.count;
        other.roots.clear();
        other.count = 0;
    }
    void decreaseKey(Item* x, int key) {
        assert(key <= x->key);
        x->key = key;
        while (x->node->parent && key < x->node->parent->item->key) swapUp(x->node);
    }
    void erase(Item* x) {
        while (x->node->parent) swapUp(x->node);
        removeRoot(x->node->kids.size());
    }
    void validate() const {
        assert(roots.empty() || roots.back());
        int total = 0;
        for (int k = 0; k < (int)roots.size(); k++) {
            if (!roots[k]) continue;
            assert(!roots[k]->parent && (int)roots[k]->kids.size() == k);
            total += check(roots[k]);
        }
        assert(total == count);
    }
};

int main() {
    BinomialHeap a, b;  // section 5
    map<int, BinomialHeap::Item*> at;
    for (int x : {7, 2, 9, 4, 6}) at[x] = a.push(x);
    for (int x : {8, 3, 5}) at[x] = b.push(x);
    a.merge(b);
    assert(a.top() == 2 && a.size() == 8 && b.size() == 0);
    a.pop();
    a.push(1);
    a.decreaseKey(at[6], 0);
    assert(a.top() == 0 && at[6]->key == 0);  // the handle followed its key
    a.erase(at[3]);  // a key that is not at a root
    a.validate();
    for (int key : {0, 1, 4, 5, 7, 8, 9}) { assert(a.top() == key); a.pop(); }
    assert(a.size() == 0);  // empty again

    mt19937 rng(3);
    BinomialHeap p;
    map<int, BinomialHeap::Item*> m;
    for (int step = 0, id = 0; step < 4000; step++) {
        int op = rng() % 8;
        if (op < 3) {
            BinomialHeap other;
            for (int i = rng() % 4; i >= 0; i--) {
                int key = (int)(rng() % 1000) * 10000 + id++;
                m[key] = other.push(key);
            }
            p.merge(other);
        } else if (!m.empty()) {
            auto [key, x] = *(op < 5 ? m.begin() : next(m.begin(), rng() % m.size()));
            m.erase(key);
            if (op < 5) p.pop();
            if (op == 5) p.erase(x);
            if (op > 5) {
                int low = key - (int)(rng() % 500) * 10000;
                p.decreaseKey(x, low);
                m[low] = x;
            }
        }
        p.validate();
        assert(p.size() == (int)m.size() && (m.empty() || p.top() == m.begin()->first));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) worst case per operation, because there are O(log n) orders and each tree has O(log n) height. `push` is O(1) amortized, like a binary counter. Space is O(n).

### P4. Fibonacci heap (Classic, Advanced)

**Problem:** Build a heap with O(1) `push` and `merge`, O(1) amortized `decreaseKey` and O(log n) amortized `pop`.

**Example:** push 10, 20, ..., 90, `pop()`, lower 90 to 15, 70 to 12, 80 to 11: `top()` is 11.

**Pattern:** Data structure implementation

**How to recognize it:** The target includes O(1) amortized `decreaseKey`.

**Key idea:** Do nothing early. `pop` repairs the root list, and marks stop trees from becoming too thin.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FibonacciHeap {
public:
    struct Node {
        int key;
        int degree = 0;     // number of children
        bool mark = false;  // lost a child since it got a parent
        Node *parent = nullptr, *child = nullptr;  // any one child
        Node *left = this, *right = this;          // circular sibling list
    };

private:
    Node* best = nullptr;  // the root with the smallest key
    int count = 0;

    static void splice(Node* a, Node* b) {  // join two different rings in O(1)
        Node *aNext = a->right, *bLast = b->left;
        a->right = b;
        b->left = a;
        bLast->right = aNext;
        aNext->left = bLast;
    }
    static Node* detach(Node* x) {  // x becomes a ring of one; returns what is left
        Node* rest = x->right == x ? nullptr : x->right;
        x->left->right = x->right;
        x->right->left = x->left;
        x->left = x->right = x;
        return rest;
    }
    void addRoot(Node* x) {  // x is a ring of one
        x->parent = nullptr;
        x->mark = false;
        if (!best) { best = x; return; }
        splice(best, x);
        if (x->key < best->key) best = x;
    }
    void cut(Node* x) {  // move x and its subtree to the root list
        Node* p = x->parent;
        Node* rest = detach(x);
        if (p->child == x) p->child = rest;
        p->degree--;
        addRoot(x);
    }
    void cascadingCut(Node* x) {
        Node* p = x->parent;
        cut(x);
        while (p->parent) {  // roots are never marked
            if (!p->mark) { p->mark = true; return; }  // first lost child
            Node* above = p->parent;
            cut(p);  // second lost child: p must leave too
            p = above;
        }
    }
    static Node* link(Node* a, Node* b) {  // two roots of equal degree
        if (b->key < a->key) swap(a, b);
        b->parent = a;
        if (a->child) splice(a->child, b);
        else a->child = b;
        a->degree++;
        return a;
    }
    void consolidate(Node* list) {  // leaves at most one root of each degree
        vector<Node*> slot;         // slot[d] is a root of degree d
        while (list) {
            Node* x = list;
            list = detach(x);
            while (x->degree < (int)slot.size() && slot[x->degree]) {
                Node* y = slot[x->degree];
                slot[x->degree] = nullptr;
                x = link(x, y);
            }
            if (x->degree >= (int)slot.size()) slot.resize(x->degree + 1);
            slot[x->degree] = x;
        }
        best = nullptr;
        for (Node* x : slot)
            if (x) addRoot(x);
    }
    static int check(const Node* first, const Node* parent) {
        int total = 0;
        const Node* x = first;
        do {
            assert(x->parent == parent && x->right->left == x);
            assert(parent ? x->key >= parent->key : !x->mark);
            int kids = 0;
            if (const Node* c = x->child) do { kids++; c = c->right; } while (c != x->child);
            assert(kids == x->degree);
            int size = 1 + (x->child ? check(x->child, x) : 0);
            int f = 1, g = 1;  // g ends as the Fibonacci number F(degree + 2)
            for (int i = 0; i < kids; i++) { g += f; f = g - f; }
            assert(size >= g);  // the bound that keeps degrees O(log n)
            total += size;
            x = x->right;
        } while (x != first);
        return total;
    }

public:
    FibonacciHeap() = default;
    FibonacciHeap(FibonacciHeap&&) = delete;
    ~FibonacciHeap() { while (best) pop(); }

    int size() const { return count; }
    int top() const { assert(best); return best->key; }
    Node* push(int key) {
        Node* x = new Node{key};
        addRoot(x);
        count++;
        return x;
    }
    void merge(FibonacciHeap& other) {
        if (&other == this || !other.best) return;
        if (!best) {
            best = other.best;
        } else {
            splice(best, other.best);
            if (other.best->key < best->key) best = other.best;
        }
        count += other.count;
        other.best = nullptr;
        other.count = 0;
    }
    void pop() {
        assert(best);
        Node* old = best;
        while (old->child) cut(old->child);
        Node* rest = detach(old);
        delete old;
        count--;
        consolidate(rest);
    }
    void decreaseKey(Node* x, int key) {
        assert(key <= x->key);
        x->key = key;
        if (x->parent && key < x->parent->key) cascadingCut(x);
        if (!x->parent && key < best->key) best = x;
    }
    void erase(Node* x) {
        if (x->parent) cascadingCut(x);
        best = x;  // force pop to remove x
        pop();
    }
    void validate() const {
        if (!best) { assert(count == 0); return; }
        assert(check(best, nullptr) == count);
        const Node* x = best;
        do { assert(x->key >= best->key); x = x->right; } while (x != best);
    }
};

int main() {
    FibonacciHeap h;  // section 6
    map<int, FibonacciHeap::Node*> at;
    for (int x = 10; x <= 90; x += 10) at[x] = h.push(x);
    h.pop();
    h.decreaseKey(at[90], 15);  // cut, and mark 80
    h.decreaseKey(at[70], 12);  // cut, and mark 60
    assert(at[80]->mark && at[60]->mark);
    h.decreaseKey(at[80], 11);  // cascading cut: 60 leaves too
    assert(!at[60]->mark && !at[60]->parent && h.top() == 11);
    h.pop();
    h.erase(at[40]);  // an inner node
    for (int key : {12, 15, 20, 30, 50, 60}) { assert(h.top() == key); h.pop(); }
    assert(h.size() == 0);  // empty again

    mt19937 rng(4);
    FibonacciHeap p;
    map<int, FibonacciHeap::Node*> m;
    for (int step = 0, id = 0; step < 4000; step++) {
        int op = rng() % 8;
        if (op < 3) {
            FibonacciHeap other;
            for (int i = rng() % 4; i >= 0; i--) {
                int key = (int)(rng() % 1000) * 10000 + id++;
                m[key] = other.push(key);
            }
            p.merge(other);
        } else if (!m.empty()) {
            auto [key, x] = *(op < 5 ? m.begin() : next(m.begin(), rng() % m.size()));
            m.erase(key);
            if (op < 5) p.pop();
            if (op == 5) p.erase(x);
            if (op > 5) {
                int low = key - (int)(rng() % 500) * 10000;
                p.decreaseKey(x, low);
                m[low] = x;
            }
        }
        p.validate();
        assert(p.size() == (int)m.size() && (m.empty() || p.top() == m.begin()->first));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `push`, `merge` and `top` O(1), `decreaseKey` O(1) amortized, `pop` and `erase` O(log n) amortized (one call can take O(n)). Space is O(n).

## Common pitfalls

1. **Recursion over a long path.** A leftist left path, a skew right path or a pairing child list can hold almost n nodes. Use loops there.
2. **One pass in a pairing `pop`.** The new root can get almost all the children again, so each pop can cost O(n). Pair them first.
3. **Not emptying the source of `merge`.** The same nodes are then deleted twice. Reset its root.
4. **Using a dead handle.** After `pop` or `erase`, the pointer is invalid. Forget it.
5. **Raising a key with `decreaseKey`.** It breaks heap order. Erase and push instead.

## Practice list

- [ ] [Network Delay Time](https://leetcode.com/problems/network-delay-time/) (LeetCode 743, Medium): use your `decreaseKey`.
- [ ] [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/) (LeetCode 1631, Medium): try a radix heap.
- [ ] [Stock Price Fluctuation](https://leetcode.com/problems/stock-price-fluctuation/) (LeetCode 2034, Medium): you need both ends.
- [ ] [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) (LeetCode 23, Hard): as an exercise, use k leftist heaps.

## Interview questions

<details>
<summary><strong>Q1. You must merge two priority queues in C++. What do you do?</strong></summary>

I move the items of the smaller `std::priority_queue` into the larger one. Each item then moves O(log n) times at most, at O(log n) per move. If one merge must be O(log n), I write a leftist heap.

</details>

<details>
<summary><strong>Q2. Why is a leftist merge O(log n) in the worst case?</strong></summary>

It only steps down the two right paths. The leftist rule makes each of them O(log n) long.

</details>

<details>
<summary><strong>Q3. Why are Fibonacci heaps rare in real code?</strong></summary>

The `pop` and `decreaseKey` bounds are amortized, so one call can be slow. Each node also carries several pointers, so a binary heap is usually faster.

</details>

<details>
<summary><strong>Q4. Why does a Fibonacci heap use marks?</strong></summary>

A node that loses a second child is cut too, so no subtree becomes very thin. Degrees stay O(log n), which keeps `pop` cheap.

</details>
