# Splay Trees and Treaps

> **Level:** Expert · **Priority:** T3 · **Time:** 150 min · **Read first:** [Binary search trees from zero](06-bst-from-zero.md), [AVL trees](07-avl-tree.md) · **Next:** [B-trees and B+ trees](10-b-tree-and-b-plus-tree.md)

Splay trees and treaps are two simple ways to keep a binary search tree fast. A treap can also cut, glue and reverse parts of a sequence.

## Quick revision

- A **binary search tree** (BST): smaller keys left, larger keys right. Its **height** (nodes on the longest path down) can reach n.
- A **splay tree** moves every node you touch to the root by **rotations** (lift a child above its parent; sorted order stays). It stores no balance data.
- **Zig** (parent is the root): rotate x. **Zig-zig** (x and parent lean the same way): rotate the **parent first**, then x. **Zig-zag**: rotate x twice.
- Splay operations are O(log n) **amortized** (averaged over a long run). One can cost O(n). Splay after a **failed** search too.
- A **treap** is a BST by key and a heap by a random **priority** (here smallest on top). Height is O(log n) **expected** (averaged over the random choices).
- **split** cuts a treap in two at a key. **merge** glues two treaps when all of the first comes before all of the second.
- A **subtree size** per node finds the k-th key.
- An **implicit treap** stores a sequence in node order, without keys. A **lazy flag** reverses a range.
- A **Cartesian tree** keeps the array order left to right and the minimum on top. A stack builds it in O(n).
- A **scapegoat tree** uses no rotations. When a node lands too deep, it rebuilds a subtree.

## How to recognize it

If all four answers are yes, think of a treap.

1. Do items get inserted or removed while you answer questions?
2. Does order matter, either **sorted order** of keys or **positions** in a sequence?
3. Do you need the k-th item, cut and glue, insert in the middle, or reverse a block? (The last two cost O(n) in a `vector`, and a basic segment tree cannot insert.)
4. Is expected O(log n) acceptable, with no worst-case promise?

| Words in the problem | What they tell you |
|---|---|
| "insert or delete at position i" in a long sequence | Implicit treap |
| "reverse the part from l to r", many times | Implicit treap with a lazy reverse flag |
| "move a block elsewhere", "rotate a segment" | Implicit treap: split, merge in a new order |
| "k-th smallest", "how many are smaller", with inserts and deletes | Treap with subtree sizes |
| "split a set at x", "join two ordered sets" | Treap split and merge |
| "recently used keys are used again", "self-adjusting tree" | Splay tree |
| "the minimum (or maximum) is the root, recurse on both sides" | Cartesian tree, built with a stack |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Only insert, delete, search, "next larger key" | [`std::set` or `std::map`](../05-core-patterns/19-ordered-set-patterns.md) | Already balanced trees. |
| Only k-th smallest | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) (values known in advance) or [policy-based trees](../12-advanced-data-structures/07-order-statistics-and-pbds.md) (GCC only) | Much shorter code. |
| "Evict the least recently used key" | [LRU cache](../13-design-problems/01-lru-and-lfu-cache.md) | No key order is needed. |
| Range sums or minimums, fixed positions | [Segment tree](../12-advanced-data-structures/01-segment-tree.md) | An array layout is enough. |
| Changes only at the two ends | [Deque](../03-linked-lists-stacks-queues/09-deque.md) | O(1), with no tree. |
| Worst-case O(log n) | [AVL](07-avl-tree.md) or [red-black tree](08-red-black-tree.md) | Neither tree here promises it. |
| Only "next smaller element" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | No tree is needed. |

## 1. The idea in plain English

Sorted inserts turn a plain BST into a chain. [AVL trees](07-avl-tree.md) fix this with strict rules. Two looser ideas follow.

- **Splay tree: a pile of papers.** A paper you use goes back on top, so popular papers stay near the top.
- **Treap: a lottery.** Each new key draws a random priority, and the smaller number sits higher. Long chains become unlikely.

## 2. Splay: zig, zig-zig, zig-zag

To **splay** a node x is to rotate it up to the root. Each step looks at its parent p and grandparent g. `A` to `D` are subtrees.

**Zig.** p is the root. Rotate x once. This can only be the last step.

```text
    p            x
   / \          / \
  x   C   ->   A   p
 / \              / \
A   B            B   C
```

**Zig-zig.** x is a left child and p is a left child (or both are right children). Rotate **p** first, then x.

```text
      g              p                x
     / \           /   \             / \
    p   D   ->    x     g     ->    A   p
   / \           / \   / \             / \
  x   C         A   B C   D           B   g
 / \                                     / \
A   B                                   C   D
```

**Zig-zag.** x is a right child and p is a left child (or the mirror). Rotate x twice. First it passes p, then g.

```text
    g              g               x
   / \            / \            /   \
  p   D    ->    x   D    ->    p     g
 / \            / \            / \   / \
A   x          p   C          A   B C   D
   / \        / \
  B   C      A   B
```

## 3. A splay tree after every operation

- **contains(key):** walk down. Splay the last node you reached, found or not.
- **insert(key):** call contains. If the key is missing, the root is now its nearest smaller or larger key. Cut beside the root and put the new key on top.
- **erase(key):** call contains. If it finds the key, remove the root. Splay the largest key of the left part, and hang the right part on its empty right side.

```text
insert 1,2,3,4,5   contains(1) -> true   contains(3) -> true
                   zig-zig, zig-zig      zig-zag, zig

        5          1                           3
       /            \                        /   \
      4              4                      1     4
     /              / \                      \     \
    3              2   5                      2     5
   /                \
  2                  3
 /
1

erase(3) -> true   contains(9) -> false
                   9 is missing; the last node reached, 5, is splayed

    2                    5
   / \                  /
  1   4                4
       \              /
        5            2
                    /
                   1
```

`contains(1)` turned height 5 into 4. On long chains, path depths about halve. Only rotating x would give 1, right child 5, then left children 4, 3, 2: height 5.

## 4. Why splaying is O(log n) amortized

**Amortized** cost is the total of a run divided by its operations ([amortized analysis](../00-start-here/07-amortized-analysis.md)). Give each node a **rank**, log2 of its subtree size. The sum of ranks is the **potential**, saved credit that is high in a badly shaped tree. The **access lemma** says:

```text
amortized rotations to splay x  <=  3 * (rank(root) - rank(x)) + 1  =  O(log n)
```

Here **amortized rotations** means real rotations plus the change in potential. A long splay lowers the potential. So m operations on at most n keys cost O((m + n) log n) in total.

## 5. Treap: split and merge

A **treap** (tree + heap) is a BST on its keys, and a parent's priority is never larger than its child's. With distinct keys and priorities, only one such tree exists. Its shape equals a BST built by inserting the keys from smallest to largest priority. Random priorities make that order random. So each node's expected **depth** (edges from the root) is O(log n).

**split(t, key)** returns two treaps: keys `< key` and `>= key`. If the root's key is `< key`, the root and its left side go to the first part, and only its right side needs cutting. Otherwise mirror this.

**merge(a, b)** needs every key in `a` to be smaller than every key in `b`. The root with the smaller priority stays on top. Its inner side (right of `a`, or left of `b`) is merged with the other treap.

- **insert(key):** split at key, then merge: left part, new node, right part.
- **erase(key):** replace the node with the merge of its two children.
- **kth(k):** with L nodes on the left: go left if `k <= L`, stop if `k == L + 1`, else go right with `k - L - 1`.

After each operation (`key:priority`, priorities chosen by hand):

```text
insert 5:40   insert 2:70   insert 8:20   insert 6:50   erase(5)

  5:40          5:40            8:20          8:20          8:20
               /               /             /             /
           2:70            5:40          5:40          6:50
                          /             /    \        /
                      2:70          2:70     6:50 2:70

before erase(5): kth(2) = 5, after: 6
```

## 6. Implicit treap: positions instead of keys

Store an array in a treap, so that reading it **in-order** (left side, node, right side) gives the array. Positions are not stored, because one insert would change many. Subtree sizes give them: the key is **implicit**. Split now cuts off **the first `count` elements**.

```text
start              [1, 2, 3, 4, 5]
reverseRange(1, 3) [1, 4, 3, 2, 5]
insertAt(2, 9)     [1, 4, 9, 3, 2, 5]
eraseAt(0)         [4, 9, 3, 2, 5]
reverseRange(0, 4) [5, 2, 3, 9, 4]
```

**Reversing** a subtree means swapping the children of every node in it, which costs O(size). Instead, flip one flag on its root. When you later visit that node, swap its children and pass the flag down. This is called **push**.

```text
    3 (flag)   push     3
   / \         ---->   / \
  2   4               4   2   children get the flag
reads 4, 3, 2       reads 4, 3, 2
```

## 7. The scapegoat tree idea

A **scapegoat tree** is a BST without balance data in its nodes. Pick `a` between 0.5 and 1, for example 2/3.

- **Insert** as usual. If the new node's depth exceeds log base `1/a` of n, walk up, counting subtree sizes, to the first ancestor with a child holding more than `a` of its subtree. Rebuild that **scapegoat** subtree into a balanced one, in linear time.
- **Delete** as usual. If n drops below `a` times the largest n since the last full rebuild, rebuild everything.

Example (a = 2/3): sorted inserts of 1 to 5 give a chain. Node 5 has depth 4, more than log base 1.5 of 5 (about 3.97). Going up, the children of nodes 4 and 3 hold 1 of 2 and 2 of 3: not more than 2/3. At node 2 it is 3 of 4, so 2-3-4-5 is rebuilt: 4 on top, children 2 and 5, and 3 under 2.

Search is O(log n) worst case, updates O(log n) amortized.

## 8. Solved problems

### P1. Cartesian tree from an array (Classic, Medium)

**Problem:** In a min Cartesian tree, the smallest value is the root, and the elements before and after it form the left and right subtrees by the same rule. Return the parent index of every element (-1 for the root). Among equal values, the leftmost is higher.

**Example:** `a = [3, 2, 6, 1, 9]` gives `[1, 3, 1, -1, 3]`. The 1 is the root. Its children are the 2 (index 1) and the 9. The 2 has children 3 and 6.

**Pattern:** Cartesian tree

**How to recognize it:** "The smallest (or largest) element is the root, recurse on both sides." Or: a tree where the minimum of any `l..r` is the deepest shared ancestor of l and r.

**Brute force:** Scan each range for its minimum, then recurse: O(n^2) time on sorted input.

**Key idea:** Read the array from left to right. The new element is the rightmost, so it belongs on the **rightmost path** (root, its right child, and so on). Keep that path on a stack. Pop every larger value. The last one popped becomes the new element's left child. The element left on top becomes its parent.

**Dry run:**

| i | a[i] | Popped | Links made | Stack values after |
|---|---|---|---|---|
| 0 | 3 | none | none | `[3]` |
| 1 | 2 | 3 | parent[0] = 1 | `[2]` |
| 2 | 6 | none | parent[2] = 1 | `[2, 6]` |
| 3 | 1 | 6, 2 | parent[1] = 3 | `[1]` |
| 4 | 9 | none | parent[4] = 3 | `[1, 9]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> cartesianTree(const vector<int>& a) {
  vector<int> parent(a.size(), -1);
  vector<int> path;  // indexes on the rightmost path, the root at the bottom
  for (int i = 0; i < (int)a.size(); i++) {
    int last = -1;
    while (!path.empty() && a[path.back()] > a[i]) {  // ">" keeps the leftmost equal value higher
      last = path.back();
      path.pop_back();
    }
    if (last != -1) parent[last] = i;  // the popped part is the left child of i
    if (!path.empty()) parent[i] = path.back();  // i is the new right child
    path.push_back(i);
  }
  return parent;
}

int main() {
  assert((cartesianTree({3, 2, 6, 1, 9}) == vector<int>{1, 3, 1, -1, 3}));
  assert(cartesianTree({}).empty());
  assert((cartesianTree({5, 5, 5}) == vector<int>{-1, 0, 1}));  // equal values
  assert((cartesianTree({3, 2, 1}) == vector<int>{1, 2, -1}));  // every step pops
  cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index is pushed once and popped at most once. O(n) space for the stack and the answer.

**Follow-up:** "Link to treaps?" For sorted keys, the Cartesian tree of the priorities is the treap: O(n).

### P2. Treap with split and merge (Classic, Hard)

**Problem:** Keep a set of distinct integers with insert, erase, contains and "k-th smallest" (k starts at 1).

**Example:** after inserting 5, 2, 8, 6, `kth(2)` is `5`, the second key in sorted order.

**Pattern:** Self-balancing tree

**How to recognize it:** A changing set with **rank** questions. `std::set` only steps to the k-th key.

**Brute force:** A sorted `vector`: fast `kth`, but O(n) insert and erase.

**Key idea:** Split and merge need no rotation cases. Every function that changes children recomputes the size.

**Dry run:** `split(root, 6)` on the fourth tree of section 5. Node 8 (`>= 6`) joins the second part, so we cut its left side. Node 5 (`< 6`) joins the first, so we cut its right side. Node 6 becomes the new left child of 8. Result: 5(left 2) and 8(left 6).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Treap {
  struct Node {
    int key;
    unsigned priority;  // smaller sits higher
    int size = 1;
    Node *left = nullptr, *right = nullptr;
    Node(int k, unsigned p) : key(k), priority(p) {}
  };
  Node* root = nullptr;
  mt19937 rng{12345};  // fixed for tests; real use: random_device

  static int sizeOf(const Node* t) { return t ? t->size : 0; }
  static void update(Node* t) { t->size = 1 + sizeOf(t->left) + sizeOf(t->right); }
  static void split(Node* t, int key, Node*& lower, Node*& rest) {  // lower: keys < key
    if (!t) { lower = rest = nullptr; return; }
    if (t->key < key) { lower = t; split(t->right, key, t->right, rest); }
    else { rest = t; split(t->left, key, lower, t->left); }
    update(t);
  }
  static Node* merge(Node* a, Node* b) {  // every key in a < every key in b
    if (!a || !b) return a ? a : b;
    Node* top = a->priority < b->priority ? a : b;
    if (top == a) a->right = merge(a->right, b);
    else b->left = merge(a, b->left);
    update(top);
    return top;
  }
  static bool removeFrom(Node*& t, int key) {
    if (!t) return false;
    if (t->key == key) {
      Node* old = t;
      t = merge(t->left, t->right);
      delete old;
      return true;
    }
    bool removed = removeFrom(key < t->key ? t->left : t->right, key);
    update(t);
    return removed;
  }
  static void destroy(Node* t) {
    if (t) { destroy(t->left); destroy(t->right); delete t; }
  }
  static bool validFrom(const Node* t, long long low, long long high) {
    if (!t) return true;
    if (t->key <= low || t->key >= high || t->size != 1 + sizeOf(t->left) + sizeOf(t->right)) return false;
    for (const Node* child : {t->left, t->right})
      if (child && child->priority < t->priority) return false;
    return validFrom(t->left, low, t->key) && validFrom(t->right, t->key, high);
  }
public:
  Treap() = default;
  Treap(const Treap&) = delete;  // a copy would delete the nodes twice
  void operator=(const Treap&) = delete;
  ~Treap() { destroy(root); }

  bool contains(int key) const {
    const Node* t = root;
    while (t && t->key != key) t = key < t->key ? t->left : t->right;
    return t != nullptr;
  }
  bool insert(int key) {
    if (contains(key)) return false;
    Node *lower, *rest;
    split(root, key, lower, rest);
    root = merge(merge(lower, new Node(key, (unsigned)rng())), rest);
    return true;
  }
  bool erase(int key) { return removeFrom(root, key); }
  int size() const { return sizeOf(root); }
  optional<int> kth(int k) const {  // empty result if k is out of range
    const Node* t = root;
    while (t) {
      int before = sizeOf(t->left);
      if (k == before + 1) return t->key;
      if (k <= before) t = t->left;
      else { k -= before + 1; t = t->right; }
    }
    return nullopt;
  }
  bool valid() const { return validFrom(root, LLONG_MIN, LLONG_MAX); }
};

int main() {
  Treap t;
  assert(!t.kth(1) && !t.erase(5) && t.size() == 0);  // empty tree
  for (int key : {5, 2, 8, 6}) t.insert(key);
  assert(t.kth(2) == 5 && t.valid());
  assert(!t.insert(6) && t.size() == 4);  // duplicate
  assert(t.erase(5) && t.kth(2) == 6 && t.valid());
  assert(!t.kth(0) && !t.kth(4));  // k out of range

  Treap fuzz;
  set<int> model;
  mt19937 rng(1);
  for (int step = 0; step < 3000; step++) {
    int key = rng() % 100;
    if (rng() % 2) assert(fuzz.insert(key) == model.insert(key).second);
    else assert(fuzz.erase(key) == (model.erase(key) == 1));
    assert(fuzz.valid() && fuzz.size() == (int)model.size());
    if (!model.empty()) {
      int k = rng() % model.size() + 1;
      assert(fuzz.kth(k) == *next(model.begin(), k - 1));
    }
  }
  cout << "All tests passed\n";
}
```

**Complexity:** O(log n) expected time per operation: each walks a few paths of that length. O(n) space, including the recursion stack.

**Follow-up:** "How many keys are smaller than x?" Walk down. At a key `< x`, add its left size plus 1 and go right. Else (also at x) go left.

### P3. Implicit treap: reverse a range (Classic, Hard)

**Problem:** Keep a sequence with insert at position p, erase at p, and reverse from l to r. Positions start at 0.

**Example:** reversing 1 to 3 in `[1, 2, 3, 4, 5]` gives `[1, 4, 3, 2, 5]`.

**Pattern:** Self-balancing tree

**How to recognize it:** Positions move after inserts, and blocks are reversed many times.

**Brute force:** `vector` with `std::reverse`: O(nq) for q operations.

**Key idea:** Two splits cut out any range as its own treap. Flip its flag, then merge back.

**Dry run:** the splits give `[1]`, `[2, 3, 4]`, `[5]`. The flipped middle reads `[4, 3, 2]`. Merging gives the answer.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ImplicitTreap {
  struct Node {
    int value;
    unsigned priority;
    int size = 1;
    bool reversed = false;  // true: this node's children are not swapped yet
    Node *left = nullptr, *right = nullptr;
    Node(int v, unsigned p) : value(v), priority(p) {}
  };
  Node* root = nullptr;
  mt19937 rng{2024};

  static int sizeOf(const Node* t) { return t ? t->size : 0; }
  static void update(Node* t) { t->size = 1 + sizeOf(t->left) + sizeOf(t->right); }
  static void flip(Node* t) { if (t) t->reversed = !t->reversed; }
  static void push(Node* t) {  // t must not be null
    if (!t->reversed) return;
    swap(t->left, t->right);
    flip(t->left);
    flip(t->right);
    t->reversed = false;
  }
  static void split(Node* t, int count, Node*& first, Node*& rest) {
    if (!t) { first = rest = nullptr; return; }
    push(t);  // "left" and "right" mean nothing before this
    int before = sizeOf(t->left);
    if (count <= before) { rest = t; split(t->left, count, first, t->left); }
    else { first = t; split(t->right, count - before - 1, t->right, rest); }
    update(t);
  }
  static Node* merge(Node* a, Node* b) {  // the sequence a, then the sequence b
    if (!a || !b) return a ? a : b;
    Node* top = a->priority < b->priority ? a : b;
    push(top);
    if (top == a) a->right = merge(a->right, b);
    else b->left = merge(a, b->left);
    update(top);
    return top;
  }
  static void collect(Node* t, vector<int>& out) {
    if (!t) return;
    push(t);
    collect(t->left, out);
    out.push_back(t->value);
    collect(t->right, out);
  }
  static void destroy(Node* t) {
    if (t) { destroy(t->left); destroy(t->right); delete t; }
  }
  static bool validFrom(const Node* t) {  // sizes and heap order
    if (!t) return true;
    for (const Node* child : {t->left, t->right})
      if (child && child->priority < t->priority) return false;
    return t->size == 1 + sizeOf(t->left) + sizeOf(t->right) && validFrom(t->left) && validFrom(t->right);
  }

public:
  ImplicitTreap() = default;
  ImplicitTreap(const ImplicitTreap&) = delete;
  void operator=(const ImplicitTreap&) = delete;
  ~ImplicitTreap() { destroy(root); }

  int size() const { return sizeOf(root); }
  void insertAt(int pos, int value) {  // 0 <= pos <= size
    Node *a, *b;
    split(root, pos, a, b);
    root = merge(merge(a, new Node(value, (unsigned)rng())), b);
  }
  void eraseAt(int pos) {  // 0 <= pos < size
    Node *a, *b, *middle, *c;
    split(root, pos, a, b);
    split(b, 1, middle, c);
    delete middle;
    root = merge(a, c);
  }
  void reverseRange(int l, int r) {  // 0 <= l <= r < size
    Node *a, *b, *middle, *c;
    split(root, l, a, b);
    split(b, r - l + 1, middle, c);
    flip(middle);
    root = merge(a, merge(middle, c));
  }
  vector<int> toVector() { vector<int> out; collect(root, out); return out; }
  bool valid() const { return validFrom(root); }
};

int main() {
  ImplicitTreap t;
  assert(t.toVector().empty());
  for (int i = 0; i < 5; i++) t.insertAt(i, i + 1);
  t.reverseRange(1, 3); assert((t.toVector() == vector<int>{1, 4, 3, 2, 5}));
  t.insertAt(2, 9); assert((t.toVector() == vector<int>{1, 4, 9, 3, 2, 5}));
  t.eraseAt(0); assert((t.toVector() == vector<int>{4, 9, 3, 2, 5}));
  t.reverseRange(0, 4); assert((t.toVector() == vector<int>{5, 2, 3, 9, 4}));

  ImplicitTreap fuzz;
  vector<int> model;
  mt19937 rng(3);
  for (int step = 0; step < 2000; step++) {
    int type = rng() % 4;
    if (model.empty() || type == 0) {
      int pos = rng() % (model.size() + 1);
      fuzz.insertAt(pos, step);
      model.insert(model.begin() + pos, step);
    } else if (type == 1) {
      int pos = rng() % model.size();
      fuzz.eraseAt(pos);
      model.erase(model.begin() + pos);
    } else {
      int l = rng() % model.size(), r = rng() % model.size();
      if (l > r) swap(l, r);
      fuzz.reverseRange(l, r);
      reverse(model.begin() + l, model.begin() + r + 1);
    }
    assert(fuzz.valid() && fuzz.toVector() == model);
  }
  cout << "All tests passed\n";
}
```

**Complexity:** insert, erase and reverse take O(log n) expected time, `toVector` O(n). O(n) space, including the recursion stack.

**Follow-up:** "Range sums?" Keep a `long long` subtree sum in `update`, and read it from the middle root.

### P4. Splay tree (Classic, Advanced)

**Problem:** Keep a set of integers in a splay tree with insert, contains and erase.

**Example:** after inserting 1 to 5, `contains(1)` returns true and leaves 1 at the root.

**Pattern:** Self-balancing tree

**How to recognize it:** An ordered set that is "self-adjusting", or where recently used keys must be fast again.

**Key idea:** Always splay the last node reached. That splay then pays for the walk down too.

**Dry run:** section 3. In `contains(1)`, the first zig-zig (p = 2, g = 3) gives `5(4(1(.,2(.,3)),.),.)`, as node(left,right). The second puts 1 on top.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SplayTree {
  struct Node {
    int key;
    Node* parent = nullptr;
    Node *left = nullptr, *right = nullptr;
    explicit Node(int k) : key(k) {}
  };
  Node* root = nullptr;
  int count = 0;

  static void rotateUp(Node* x) {  // x takes the place of its parent
    Node* p = x->parent;
    Node* g = p->parent;
    bool isLeft = p->left == x;
    Node*& inner = isLeft ? x->right : x->left;  // this subtree moves from x to p
    (isLeft ? p->left : p->right) = inner;
    if (inner) inner->parent = p;
    inner = p;
    p->parent = x;
    x->parent = g;
    if (g) (g->left == p ? g->left : g->right) = x;
  }
  void splay(Node* x) {
    while (x->parent) {
      Node* p = x->parent;
      Node* g = p->parent;
      if (g) rotateUp((g->left == p) == (p->left == x) ? p : x);
      rotateUp(x);
    }
    root = x;
  }
  static bool validFrom(const Node* t, const Node* parent, long long low, long long high, int& seen) {
    if (!t) return true;
    seen++;
    if (t->parent != parent || t->key <= low || t->key >= high) return false;
    return validFrom(t->left, t, low, t->key, seen) && validFrom(t->right, t, t->key, high, seen);
  }
  static string shapeOf(const Node* t) {
    if (!t) return ".";
    if (!t->left && !t->right) return to_string(t->key);
    return to_string(t->key) + "(" + shapeOf(t->left) + "," + shapeOf(t->right) + ")";
  }

public:
  SplayTree() = default;
  SplayTree(const SplayTree&) = delete;
  void operator=(const SplayTree&) = delete;
  ~SplayTree() {  // no recursion: height can be n
    vector<Node*> all{root};
    for (size_t i = 0; i < all.size(); i++)
      if (all[i]) all.insert(all.end(), {all[i]->left, all[i]->right});
    for (Node* t : all) delete t;
  }

  bool contains(int key) {  // not const: changes the shape
    Node* last = nullptr;
    for (Node* t = root; t; t = key < t->key ? t->left : t->right) {
      last = t;
      if (t->key == key) break;
    }
    if (last) splay(last);  // also after a miss
    return root && root->key == key;
  }
  bool insert(int key) {
    if (contains(key)) return false;
    Node* node = new Node(key);
    if (root) {  // the root is now the nearest smaller or larger key
      bool rootIsSmaller = root->key < key;
      Node*& moved = rootIsSmaller ? root->right : root->left;
      (rootIsSmaller ? node->left : node->right) = root;
      (rootIsSmaller ? node->right : node->left) = moved;
      if (moved) moved->parent = node;
      moved = nullptr;
      root->parent = node;
    }
    root = node;
    count++;
    return true;
  }
  bool erase(int key) {
    if (!contains(key)) return false;  // otherwise the key is now the root
    Node *old = root, *left = old->left, *right = old->right;
    if (left) {
      left->parent = nullptr;  // splay stops at the top of the left part
      Node* biggest = left;
      while (biggest->right) biggest = biggest->right;
      splay(biggest);
      biggest->right = right;
      if (right) right->parent = biggest;
    } else {
      root = right;
      if (right) right->parent = nullptr;
    }
    delete old;
    count--;
    return true;
  }
  int size() const { return count; }
  bool valid() const {  // recursive: small trees only
    int seen = 0;
    return validFrom(root, nullptr, LLONG_MIN, LLONG_MAX, seen) && seen == count;
  }
  string shape() const { return shapeOf(root); }
};

int main() {
  SplayTree t;
  assert(!t.contains(1) && !t.erase(1) && t.size() == 0);  // empty tree
  for (int key = 1; key <= 5; key++) assert(t.insert(key));
  assert(t.shape() == "5(4(3(2(1,.),.),.),.)");
  assert(t.contains(1) && t.shape() == "1(.,4(2(.,3),5))");
  assert(t.contains(3) && t.shape() == "3(1(.,2),4(.,5))");
  assert(t.erase(3) && t.shape() == "2(1,4(.,5))");
  assert(!t.contains(9) && t.shape() == "5(4(2(1,.),.),.)");  // a miss splays too
  assert(!t.insert(4) && t.size() == 4 && t.valid());

  SplayTree fuzz;
  set<int> model;
  mt19937 rng(5);
  for (int step = 0; step < 4000; step++) {
    int key = rng() % 100, type = rng() % 3;
    if (type == 0) assert(fuzz.insert(key) == model.insert(key).second);
    else if (type == 1) assert(fuzz.erase(key) == (model.erase(key) == 1));
    else assert(fuzz.contains(key) == (model.count(key) == 1));
    assert(fuzz.valid() && fuzz.size() == (int)model.size());
  }
  cout << "All tests passed\n";
}
```

**Complexity:** O(log n) amortized time per operation (access lemma), O(n) worst case. O(n) space. Insert, contains and erase do not recurse.

**Follow-up:** "k-th smallest?" Store subtree sizes, update them wherever a child changes (in `rotateUp`, p before x), and splay the node found.

## Common pitfalls

1. **No splay after a failed search.** A repeated deep miss costs O(n) each time.
2. **Zig-zig as two rotations of x.** Long chains stay long (section 3). Rotate p first.
3. **Recursion on a splay tree.** Height can be n, so a recursive destructor can overflow. Use your own stack.
4. **Forgetting `update` or `push`.** Update the size after a child changes. Push the flag before reading a child.
5. **Weak priorities or wrong merge order.** `rand()` is only promised to reach 32767, so large treaps get ties: use `mt19937`. `merge(a, b)` never compares keys, so all of `a` must come first.

## Practice list

- [ ] [Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) (LeetCode 230, Medium): use subtree sizes.
- [ ] [Maximum Binary Tree](https://leetcode.com/problems/maximum-binary-tree/) (LeetCode 654, Medium): a max Cartesian tree.
- [ ] [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) (LeetCode 315, Hard): go right to left, count smaller, then insert. Keep duplicates.
- [ ] [Sliding Window Median](https://leetcode.com/problems/sliding-window-median/) (LeetCode 480, Hard): allow duplicates, use `kth`.

## Interview questions

<details>
<summary><strong>Q1. Why is a treap balanced?</strong></summary>

Its shape is the BST built by inserting keys in priority order. That order is random, so expected depth is O(log n). No input can force a bad shape without guessing the priorities.

</details>

<details>
<summary><strong>Q2. A splay operation can cost O(n). Why call it O(log n)?</strong></summary>

The bound covers a long run. Earlier cheap operations built the deep path and saved credit. The expensive splay spends it and makes the path shallower. With per-request deadlines, I use an AVL tree.

</details>

<details>
<summary><strong>Q3. How do you reverse a range in O(log n) expected time?</strong></summary>

Two splits cut the range out of an implicit treap. I flip a lazy flag on its root and merge back.

</details>

<details>
<summary><strong>Q4. When would you pick a treap over `std::set`?</strong></summary>

When I need the k-th key, a rank, or a cut at a key. Otherwise `std::set`.

</details>
