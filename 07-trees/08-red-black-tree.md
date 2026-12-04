# Red-Black Trees

> **Level:** Advanced · **Priority:** T2 · **Time:** 180 min · **Read first:** [Binary search trees from zero](06-bst-from-zero.md), [AVL trees](07-avl-tree.md) · **Next:** [Splay trees and treaps](09-splay-tree-and-treap.md)

A red-black tree is a binary search tree that colors each node red or black to keep itself short. It is the usual tree behind `std::map` and `std::set`, so interviewers like to ask how it works.

## Quick revision

- A **binary search tree** (BST) keeps smaller keys left and larger keys right. Its operations cost O(height).
- **NIL** is the empty child. In the code it is one shared black node, called a **sentinel**. A **real node** holds a key.
- The five rules: (1) every node is red or black, (2) the root is black, (3) every NIL is black, (4) a red node has no red child, (5) from any node, every path down to a NIL has the same number of black nodes.
- **Height** (real nodes on the longest path down) is at most **2 log2(n + 1)** for n keys.
- A **rotation** lifts a child above its parent. It keeps the sorted order and costs O(1).
- **Insert:** add a red node. Fix only if its parent is red. Look at the **uncle** (the parent's sibling).
- **Case 1,** red uncle: recolor, then check again from the grandparent.
- **Case 2,** black uncle, triangle: rotate at the parent. This gives case 3.
- **Case 3,** black uncle, line: recolor, rotate at the grandparent, stop.
- **Delete:** with two children, remove the successor instead. Removing a black node can leave one side one black short: look at the **sibling**.
- Delete cases: (1) red sibling, (2) black sibling with two black children, (3) only the near child red, (4) far child red.
- Rotations: at most **2** per insert and **3** per delete. Search, insert and delete are O(log n).
- A red-black tree is a **2-3-4 tree** in disguise: a black node plus its red children form one wide node.

## How to recognize it

A red-black tree is a **balanced BST**: a BST that keeps its height O(log n). Ask these four questions. If all four answers are yes, you need a balanced BST.

1. Does the data change while you answer questions about it?
2. Do the questions depend on sorted order, such as "next larger", "smallest" or "all keys from a to b"?
3. Is a hash table (no order) or a heap (only the top) not enough?
4. Must every operation stay O(log n), even if the keys arrive sorted?

In a coding round, "yes" four times means `std::set` or `std::map`. You write a red-black tree yourself only when the question names it.

| Words in the problem | What they tell you |
|---|---|
| "red-black", "node colors", "black height" | Use the rules and cases of this chapter |
| "how does `std::map` work", "why is it O(log n)" | Explain the five rules and the height limit |
| "keep the keys sorted while you insert and delete" | `std::set` or `std::map` |
| "next larger", "closest", "floor", "ceiling" | `lower_bound` or `upper_bound`, then maybe step back once |
| "book a time if it does not overlap", requests arrive one by one | `std::map` from start to end, and check the two neighbors |
| "duplicates allowed", "remove one copy" | `std::multiset` |
| "guaranteed O(log n) in the worst case" | A balanced BST, not a hash table |
| "bounded number of rotations", "many writes" | Red-black rather than AVL |

Compare the choices:

| Operation | Sorted array | Hash table | Heap | Red-black tree |
|---|---|---|---|---|
| Search a key | O(log n) | O(1) average | O(n) | O(log n) |
| Insert | O(n) | O(1) average | O(log n) | O(log n) |
| Delete a given key | O(n) | O(1) average | O(n) to find it | O(log n) |
| Next larger key | O(log n) | O(n) | O(n) | O(log n) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Only exact lookups | [Hash table](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) | O(1) on average, and order is never asked. |
| Only the smallest or the largest | [Heap](11-heap-from-zero.md) | Less work, stored in one array. |
| The data never changes | [Sort, then binary search](../04-sorting-searching/06-binary-search-basics.md) | Nothing needs rebalancing. |
| Many lookups, few writes, and you write the tree | [AVL tree](07-avl-tree.md) | Its height limit is lower and its code is shorter. |
| You must write a balanced tree quickly, or split and join it | [Treap](09-splay-tree-and-treap.md) | Far fewer cases. Its O(log n) is expected (an average over random choices), not guaranteed. |
| "k-th smallest" or "how many are smaller", with updates | [Order statistics trees](../12-advanced-data-structures/07-order-statistics-and-pbds.md) | `std::set` has no ranks. The tree needs subtree sizes. |
| Sums over positions in an array | [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) | The positions are fixed, so no balancing is needed. |
| Keys stored on disk | [B-tree](10-b-tree-and-b-plus-tree.md) | Wide nodes mean fewer slow reads. |

## 1. The idea in plain English

Think of chains of managers in a company. "All chains have equal length" is too strict to keep. So there are two kinds of people:

- **Black** nodes are counted. Every chain from the top down has the **same number** of them.
- **Red** nodes are free extras. But two reds are **never** next to each other.

So even a chain that alternates colors is at most about twice as long as an all-black one.

Insert 10, 20, 30 into a plain BST and into a red-black tree:

```text
Plain BST          Red-black tree

10                      20B
  \                    /   \
   20               10R     30R
     \
      30
```

The plain BST is a chain. The red-black tree saw two reds in a row, so it rotated and recolored. (`B` means black and `R` means red.)

## 2. The five rules

1. Every node is **red** or **black**.
2. The **root** is black.
3. Every **NIL** (empty child) is black.
4. A **red node has no red child**.
5. For every node, all paths from it down to a NIL contain the **same number of black nodes**.

A valid tree (the NIL children are not drawn):

```text
             12B
          /       \
       10R         20R
      /   \       /   \
    5B    11B   15B    30B
   /
 1R
```

Every path from 12 down to a NIL passes 3 black nodes, counting 12 and the NIL. For example 12, 10, 5, NIL and 12, 20, 30, NIL.

Two broken trees:

```text
  20B                  10B
 /                       \
10R        rule 4         20B        rule 5: 10 -> NIL has 2 blacks,
 \         broken                    10 -> 20 -> NIL has 3
  15R
```

Remember this: **if a node has exactly one real child, the node is black, and the child is red with no real children.** The empty side has one black below the node (the NIL). A black child, or any black node under a red child, would give the other side two. So the child is red, and rule 4 makes the node black.

## 3. Why the height is at most 2 log2(n + 1)

The **black height** `bh(x)` is the number of black nodes on a path from `x` down to a NIL, counting the NIL but not `x`. Rule 5 makes it the same on every path. Above, `bh(12) = 2`.

**Step 1: a subtree with root `x` has at least `2^bh(x) - 1` real nodes.** Use induction (prove the smallest case, then build upward).

- A NIL has `bh = 0` and `2^0 - 1 = 0` real nodes.
- A real node `x` has two children. Each child has black height `bh(x)` (if red) or `bh(x) - 1` (if black).
- So each child subtree has at least `2^(bh(x)-1) - 1` nodes.
- Two of them plus `x` give at least `2^bh(x) - 1`.

**Step 2: `bh(root)` is at least half the height `h`.** Take the longest path, with `h` real nodes. It starts at a black root, and no two reds touch. So at least half of those `h` nodes are black. `bh(root)` drops the root from the count but adds the NIL, so it equals that number.

**Together:** `n >= 2^(h/2) - 1`, so `h <= 2 log2(n + 1)`. For a million keys the height is at most 39. A plain BST can reach a height of a million.

## 4. Relation to 2-3-4 trees

A **2-3-4 tree** is a search tree whose nodes hold 1, 2 or 3 sorted keys. An inner node has one child more than keys. All leaves are on the same level. (It is a small [B-tree](10-b-tree-and-b-plus-tree.md).)

Merge every red node into its black parent, and a red-black tree becomes a 2-3-4 tree:

```text
Red-black                          2-3-4 tree

             12B                         [10 12 20]
          /       \                    /    |    |   \
       10R         20R             [1 5]  [11]  [15]  [30]
      /   \       /   \
    5B    11B   15B    30B
   /
 1R
```

This explains the rules. Rule 4 says a wide node holds at most 3 keys. Rule 5 says all leaves are on one level. It also explains the repairs:

| Red-black step | Meaning in the 2-3-4 tree |
|---|---|
| Add a red node | Add a key to a leaf node |
| Insert case 1 (red uncle) | The node would hold 4 keys, so **split** it and send the grandparent key up |
| Insert cases 2 and 3 | The key fits, but the node has a bad shape, so redraw it |
| Delete a black node with no real child | A one-key node becomes empty |
| Delete case 2 | The sibling node has one key, so **merge** with it and pull a key down from the parent |
| Delete cases 3 and 4 | The sibling node has spare keys, so **borrow** one through the parent |
| Delete case 1 | Redraw the parent's wide node, so that `x` gets a sibling from the level below |

## 5. Rotations

A **rotation** lifts a child above its parent. [AVL trees](07-avl-tree.md) use the same move.

```text
       p            rotate left at p            y
      / \           ---------------->          / \
     A   y                                    p   C
        / \         <----------------        / \
       B   C        rotate right at y       A   B
```

The sorted order `A, p, B, y, C` is the same on both sides. Only three places change:

1. `B` moves from `y` to `p`.
2. `y` takes the old place of `p` (under `p`'s parent, or as the root).
3. `p` becomes a child of `y`.

Each node also stores a `parent` pointer, because the repairs walk upward. So every moved link must be set in both directions. **A rotation never changes colors.** The cases recolor separately.

The code stores the children as `child[0]` (left) and `child[1]` (right). Then `rotate(node, side)` moves `node` down to `side`, and `1 - side` is the other side. One function handles both directions, and each mirror case is written only once.

## 6. Insertion cases

First insert as in a plain BST, and color the new node **red**. Why red? A black node would give some paths one extra black and break rule 5. A red node can only break rule 4 (red parent) or rule 2 (it is the root).

If the new node is the root, paint it black. If its parent is black, you are done. If the parent is red, the **grandparent** exists and is black. Name the nodes: `x` (the red node with the problem), `P` (parent), `G` (grandparent) and `U` (**uncle**, the other child of `G`). `U` may be NIL, which is black. In the drawings `P` is a left child. For a right child, swap left and right. Lower subtrees are not drawn.

| Uncle | Shape of `G`, `P`, `x` | Case | Work | Then |
|---|---|---|---|---|
| Red | Any | 1 | Recolor | `G` becomes `x`, repeat |
| Black | Triangle (a bend) | 2 | Rotate at `P` | Go to case 3 |
| Black | Line (straight) | 3 | Recolor, rotate at `G` | Done |

### Case 1: red uncle

```text
       G(B)                      G(R)   <- the new x
      /    \                    /    \
   P(R)    U(R)     ===>     P(B)    U(B)
   /                         /
 x(R)                      x(R)
```

Every path through `G` had one black from these three nodes (`G`), and it still has one (`P` or `U`). But `G` is now red, and its parent may be red too. So repeat from `G`. If `G` is the root, paint it black. Then every path gains one black, so rule 5 still holds.

### Case 2: black uncle, triangle

```text
      G(B)                           G(B)
     /    \       rotate left       /    \
  P(R)    U(B)       at P         x(R)    U(B)
     \            ===>            /
     x(R)                       P(R)
```

There are still two reds in a row, but now they form a line. Swap the names `x` and `P`, and continue with case 3. No path changes its number of black nodes.

### Case 3: black uncle, line

```text
        G(B)                           P(B)
       /    \    P black, G red,      /    \
    P(R)    U(B)  rotate right     x(R)    G(R)
    /                at G                     \
  x(R)              ===>                       U(B)
```

Each path still passes the same number of blacks: `P` took the black job of `G`. The top of this part is black, so nothing above can clash. The repair is finished. Insert uses at most 2 rotations (case 2, then case 3).

## 7. Deletion cases

**First, make the job smaller.** If the node has two real children, copy the key of its **successor** (the next larger key: go right once, then left as far as possible) into it. Then remove the successor instead. So the node you really remove has at most one real child.

| The removed node | What to do |
|---|---|
| Is red | Nothing. It has no real child (section 2), and no black count changes. |
| Is black with one child | The child is red. Move it up and paint it black. |
| Is black with no real child | A NIL takes its place, and paths through that spot are **one black short**. Repair. |

Call the short spot `x`. Some call `x` "double black". Look at its **sibling** `S`. It is a real node, because its side has more black nodes than a bare NIL. `N` is the **near** child of `S` (on the side of `x`), and `F` is the **far** child. In the drawings `x` is a left child. For a right child, swap left and right. A NIL child counts as black.

| Sibling `S` | Children of `S` | Case | Then |
|---|---|---|---|
| Red | Both black (rule 4) | 1 | `x` has a black sibling now: go on to case 2, 3 or 4 |
| Black | Both black | 2 | Move the problem to the parent |
| Black | `N` red, `F` black | 3 | Go to case 4 |
| Black | `F` red (`N` any) | 4 | Done |

`(c)` below means "either color, and the cases keep track of it". `(?)` means "either color, and it stays".

### Case 1: red sibling

```text
S black, P red, rotate left at P

     P(B)                          S(B)
    /    \                        /    \
   x      S(R)        ===>      P(R)    F(B)
         /    \                /    \
      N(B)    F(B)            x      N(B)   <- new sibling
```

No path changes its number of blacks. `x` is still short, but its sibling `N` is black.

### Case 2: black sibling with two black children

```text
S red

     P(c)                          P(c)     <- the new x
    /    \                        /    \
   x      S(B)        ===>       x      S(R)
         /    \                        /    \
      N(B)    F(B)                  N(B)    F(B)
```

The sibling side loses one black, so both sides match. But the whole subtree of `P` is now one short, so `P` becomes `x`. If `P` is red, paint it black and stop: that pays back the missing black and removes the red pair `P`, `S`. If `P` is the root, stop too, because then every path in the tree is shorter by the same one.

### Case 3: only the near child is red

```text
N black, S red, rotate right at S

     P(c)                          P(c)
    /    \                        /    \
   x      S(B)        ===>       x      N(B)   <- new sibling
         /    \                            \
      N(R)    F(B)                          S(R)
                                              \
                                              F(B)
```

No path changes its number of blacks. This only prepares case 4: the new sibling is black and its far child is red.

### Case 4: the far child is red

```text
S takes the color of P, P and F black, rotate left at P

     P(c)                          S(c)
    /    \                        /    \
   x      S(B)        ===>      P(B)    F(B)
         /    \                /    \
      N(?)    F(R)            x      N(?)
```

Paths to `x` gain one black: `P`. Paths to `N` and `F` keep their count. The top keeps color `c`, so nothing above changes. Done.

Delete uses at most **3** rotations. Case 2 can repeat up the tree, but it only recolors. After case 1, `P` is red, so a following case 2 ends at once. Otherwise case 3 and case 4 add at most 2 rotations.

## 8. AVL vs red-black

| | [AVL](07-avl-tree.md) | Red-black |
|---|---|---|
| Balance rule | Child heights differ by at most 1 | The five color rules |
| Height limit | About 1.44 log2 n | 2 log2(n + 1) |
| Rotations per insert | At most 2 | At most 2 |
| Rotations per delete | O(log n) | At most 3 |
| Extra data per node | Height or balance factor | One color bit |
| Code | Shorter | More cases |
| Good for | Mostly lookups | Many writes, general libraries |

## 9. std::map

A `std::map` keeps key-value pairs sorted by key. A `std::set` keeps only keys. The C++ standard demands logarithmic operations but does not name a tree. The common standard libraries (GCC, Clang and Microsoft) use red-black trees. [AVL trees](07-avl-tree.md) lists the `std::set` calls. These matter for a map:

| Call | What it does | Time |
|---|---|---|
| `m[key]` | Gives the value. **Inserts** a default value if the key is missing | O(log n) |
| `m.find(key)` | Iterator to the pair, or `m.end()` | O(log n) |
| `m.lower_bound(key)` | First pair with key >= `key` | O(log n) |
| `m.erase(key)` | Removes by key | O(log n) |
| `m.erase(it)` | Removes at an iterator, with no search | O(1) amortized (averaged over many calls) |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    map<int, string> seats;  // seat number -> name
    seats[30] = "Chen";
    seats[10] = "Asha";
    seats[20] = "Bilal";
    assert(seats.begin()->first == 10 && seats.rbegin()->first == 30);  // sorted by key

    assert(seats.lower_bound(20)->first == 20);  // first key >= 20
    assert(seats.upper_bound(20)->first == 30);  // first key > 20
    auto above = seats.upper_bound(25);
    assert(above != seats.begin() && prev(above)->first == 20);  // floor of 25

    assert(seats.count(99) == 0 && seats.size() == 3);  // count only looks
    string name = seats[99];                            // [] inserts an empty name
    assert(name.empty() && seats.size() == 4);

    string* bilal = &seats[20];
    seats.erase(10);
    seats[5] = "Dana";
    assert(*bilal == "Bilal");  // inserting and erasing others never moves an element
    cout << "All tests passed\n";
}
```

## 10. Solved problems

Trees are written on one line as `key`, color, then `(left,right)`. A `-` is an empty side. So `20B(10R,-)` is a black 20 with a red left child 10.

### P1. Red-black insertion with all fix-up cases (Classic, Hard)

**Problem:** Insert integer keys one at a time into an empty red-black tree. Ignore a key that is already there. All five rules must hold after each insert.

**Example:** Inserting 10, 20, 30 gives `20B(10R,30R)`, because 30 makes a red line that needs one rotation.

**Pattern:** Self-balancing tree, Data structure implementation

**How to recognize it:** The question names red-black trees. It asks you to draw the tree after some inserts, or to code the insert repair.

**Brute force:** Keep the keys in a sorted array and rebuild a balanced tree after each insert. That is O(n) per insert.

**Key idea:** A new red node can break one thing only: a red parent (or a red root). The uncle's color chooses the repair.

**Dry run:** insert 10, 20, 30, 15, 12, 11, 5, 1.

| Insert | What the repair sees | Cases | Tree after |
|---|---|---|---|
| 10 | It is the root, so paint it black | none | `10B` |
| 20 | Parent 10 is black | none | `10B(-,20R)` |
| 30 | Parent 20 red, uncle NIL, line | 3 | `20B(10R,30R)` |
| 15 | Parent 10 red, uncle 30 red | 1 | `20B(10B(-,15R),30B)` |
| 12 | Parent 15 red, uncle NIL, triangle | 2, 3 | `20B(12B(10R,15R),30B)` |
| 11 | Parent 10 red, uncle 15 red | 1 | `20B(12R(10B(-,11R),15B),30B)` |
| 5 | Parent 10 is black | none | `20B(12R(10B(5R,11R),15B),30B)` |
| 1 | Parent 5 red, uncle 11 red. Then at 10: parent 12 red, uncle 30 black, line | 1, 3 | `12B(10R(5B(1R,-),11B),20R(15B,30B))` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RedBlackInsert {
    struct Node {
        int key;
        bool red;
        Node* child[2];  // 0 is left, 1 is right
        Node* parent;
    };

    Node* nil;  // the sentinel
    Node* root;

    int sideOf(const Node* node) const { return node == node->parent->child[1] ? 1 : 0; }

    // `node` moves down to `side`. Its child on the other side rises.
    void rotate(Node* node, int side) {
        Node* up = node->child[1 - side];
        node->child[1 - side] = up->child[side];
        if (up->child[side] != nil) up->child[side]->parent = node;
        if (node->parent == nil) root = up;
        else node->parent->child[sideOf(node)] = up;
        up->parent = node->parent;
        up->child[side] = node;
        node->parent = up;
    }

    void fix(Node* node) {
        while (node->parent->red) {
            Node* parent = node->parent;
            Node* grand = parent->parent;  // real, because a red node is never the root
            int side = sideOf(parent);
            Node* uncle = grand->child[1 - side];
            if (uncle->red) {  // case 1: no rotation, but grand may now clash above
                used += "1";
                parent->red = uncle->red = false;
                grand->red = true;
                node = grand;
                continue;
            }
            if (sideOf(node) != side) {  // case 2: triangle
                used += "2";
                rotate(parent, side);
                swap(node, parent);  // `parent` is again the upper node of the pair
            }
            used += "3";  // case 3: line
            parent->red = false;
            grand->red = true;
            rotate(grand, 1 - side);
        }
        root->red = false;  // rule 2
    }

    string show(const Node* node) const {
        if (node == nil) return "-";
        string text = to_string(node->key) + (node->red ? "R" : "B");
        if (node->child[0] == nil && node->child[1] == nil) return text;
        return text + "(" + show(node->child[0]) + "," + show(node->child[1]) + ")";
    }

    void destroy(Node* node) {
        if (node == nil) return;
        destroy(node->child[0]);
        destroy(node->child[1]);
        delete node;
    }

public:
    string used;  // the case numbers used by the last insert

    RedBlackInsert() : nil(new Node{0, false, {nullptr, nullptr}, nullptr}), root(nil) {}
    ~RedBlackInsert() {
        destroy(root);
        delete nil;
    }
    RedBlackInsert(const RedBlackInsert&) = delete;
    RedBlackInsert& operator=(const RedBlackInsert&) = delete;

    string show() const { return show(root); }

    bool insert(int key) {
        used.clear();
        Node* parent = nil;
        Node* current = root;
        int side = 0;
        while (current != nil) {
            if (key == current->key) return false;
            parent = current;
            side = key < current->key ? 0 : 1;
            current = current->child[side];
        }
        Node* node = new Node{key, true, {nil, nil}, parent};  // new nodes are red
        if (parent == nil) root = node;
        else parent->child[side] = node;
        fix(node);
        return true;
    }
};

int main() {
    RedBlackInsert tree;
    assert(tree.show() == "-");  // empty tree

    struct Step { int key; string cases, after; };
    vector<Step> steps = {
        {10, "", "10B"},
        {20, "", "10B(-,20R)"},
        {30, "3", "20B(10R,30R)"},
        {15, "1", "20B(10B(-,15R),30B)"},
        {12, "23", "20B(12B(10R,15R),30B)"},
        {11, "1", "20B(12R(10B(-,11R),15B),30B)"},
        {5, "", "20B(12R(10B(5R,11R),15B),30B)"},
        {1, "13", "12B(10R(5B(1R,-),11B),20R(15B,30B))"}};
    for (const Step& step : steps) {
        bool added = tree.insert(step.key);
        assert(added);
        assert(tree.used == step.cases);
        assert(tree.show() == step.after);
    }
    assert(!tree.insert(15));  // a repeated key changes nothing
    assert(tree.show() == steps.back().after);

    RedBlackInsert mirror;  // negated keys must give the mirror image
    for (const Step& step : steps) mirror.insert(-step.key);
    assert(mirror.show() == "-12B(-20R(-30B,-15B),-10R(-11B,-5B(-,-1R)))");
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time per insert. The walk down costs O(height), case 1 climbs two levels each time, and there are at most 2 rotations. O(n) space for the tree and O(1) extra per insert, because both are loops. (The `used` log and the recursive `show` are only for the tests.)

**Edge cases:** the empty tree; a repeated key; keys that arrive in the mirror order.

**Follow-up:** "How would you store duplicates?" Keep a count in each node. A repeated key raises the count, and the shape does not change.

### P2. Red-black deletion with all fix-up cases (Classic, Advanced)

**Problem:** Delete keys from a red-black tree and keep all five rules after every delete. A missing key changes nothing. The code is the complete class, with insert, delete, search and size.

**Example:** Deleting 20 from `20B(10R,30R)` gives `30B(10R,-)`. The successor 30 is copied up, and its old red node is removed.

**Pattern:** Self-balancing tree, Data structure implementation

**How to recognize it:** The question says "delete from a red-black tree" or "double black", or asks you to build the whole tree yourself.

**Brute force:** Rebuild the tree from the remaining keys after each delete. That is O(n) per delete.

**Key idea:** First reduce to removing a node with at most one real child. Only a black node with no red child to repaint leaves a shortage. The colors of the sibling and its children pick the repair.

**Dry run:** start with the last tree of P1, `12B(10R(5B(1R,-),11B),20R(15B,30B))`.

| Delete | What happens | Cases | Tree after |
|---|---|---|---|
| 1 | A red node, just remove it | none | `12B(10R(5B,11B),20R(15B,30B))` |
| 12 | Copy 15 up, remove the black node of 15. Sibling 30 turns red, and red parent 20 turns black | 2 | `15B(10R(5B,11B),20B(-,30R))` |
| 20 | Black with one red child: 30 moves up and turns black | none | `15B(10R(5B,11B),30B)` |
| 30 | Sibling 10 is red. The new sibling 11 has no red child | 1, 2 | `10B(5B,15B(11R,-))` |
| 5 | Sibling 15: near child 11 red, far child NIL | 3, 4 | `11B(10B,15B)` |
| 10 | Sibling 15 has no red child, and the root becomes `x` | 2 | `11B(-,15R)` |
| 11 | The root with one red child | none | `15B` |
| 15 | The last node | none | `-` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RedBlackTree {
    enum Color { RED, BLACK };
    static constexpr int LEFT = 0, RIGHT = 1;  // 1 - side is the other side

    struct Node {
        int key;
        Color color;
        Node* child[2];
        Node* parent;
    };

    Node* nil;   // one shared black node: every empty child, and the parent of the root
    Node* root;
    int total = 0;

    int sideOf(const Node* node) const {
        return node == node->parent->child[RIGHT] ? RIGHT : LEFT;
    }

    // Hang `fresh` in the place where `old` hangs now.
    void replace(Node* old, Node* fresh) {
        if (old->parent == nil) root = fresh;
        else old->parent->child[sideOf(old)] = fresh;
        fresh->parent = old->parent;  // set even when fresh is nil: eraseFix needs it
    }

    // `node` moves down to `side`. Its child on the other side rises. Colors do not change.
    void rotate(Node* node, int side) {
        Node* up = node->child[1 - side];
        node->child[1 - side] = up->child[side];
        if (up->child[side] != nil) up->child[side]->parent = node;
        replace(node, up);
        up->child[side] = node;
        node->parent = up;
    }

    void insertFix(Node* node) {
        while (node->parent->color == RED) {
            Node* parent = node->parent;
            Node* grand = parent->parent;  // a real node, because a red node is never the root
            int side = sideOf(parent);
            Node* uncle = grand->child[1 - side];
            if (uncle->color == RED) {  // case 1: recolor, then check from grand
                used += "1";
                parent->color = uncle->color = BLACK;
                grand->color = RED;
                node = grand;
                continue;
            }
            if (sideOf(node) != side) {  // case 2: triangle, turn it into a line
                used += "2";
                rotate(parent, side);
                swap(node, parent);
            }
            used += "3";  // case 3: line
            parent->color = BLACK;
            grand->color = RED;
            rotate(grand, 1 - side);
        }
        root->color = BLACK;
    }

    // The paths through x have one black node too few.
    void eraseFix(Node* x) {
        while (x != root && x->color == BLACK) {
            Node* parent = x->parent;
            int side = sideOf(x);  // works for nil too, because the sibling is a real node
            Node* sibling = parent->child[1 - side];
            if (sibling->color == RED) {  // case 1: get a black sibling
                used += "1";
                sibling->color = BLACK;
                parent->color = RED;
                rotate(parent, side);
                sibling = parent->child[1 - side];
            }
            if (sibling->child[LEFT]->color == BLACK && sibling->child[RIGHT]->color == BLACK) {
                used += "2";  // case 2: both sides lose one black, move the problem up
                sibling->color = RED;
                x = parent;
                continue;
            }
            if (sibling->child[1 - side]->color == BLACK) {  // case 3: only the near child is red
                used += "3";
                sibling->child[side]->color = BLACK;
                sibling->color = RED;
                rotate(sibling, 1 - side);
                sibling = parent->child[1 - side];
            }
            used += "4";  // case 4: the far child is red, this ends the repair
            sibling->color = parent->color;
            parent->color = BLACK;
            sibling->child[1 - side]->color = BLACK;
            rotate(parent, side);
            x = root;
        }
        x->color = BLACK;  // a red x absorbs the missing black
    }

    Node* find(int key) const {
        Node* current = root;
        while (current != nil && current->key != key)
            current = current->child[key < current->key ? LEFT : RIGHT];
        return current;
    }

    // Black nodes on every path down to nil, or -1 if something is broken.
    int check(const Node* node, long long low, long long high) const {
        if (node == nil) return 1;
        if (node->key <= low || node->key >= high) return -1;  // search order
        for (const Node* next : node->child) {
            if (next != nil && next->parent != node) return -1;
            if (node->color == RED && next->color == RED) return -1;  // rule 4
        }
        int a = check(node->child[LEFT], low, node->key);
        int b = check(node->child[RIGHT], node->key, high);
        if (a < 0 || a != b) return -1;  // rule 5
        return a + (node->color == BLACK ? 1 : 0);
    }

    string show(const Node* node) const {
        if (node == nil) return "-";
        string text = to_string(node->key) + (node->color == RED ? "R" : "B");
        if (node->child[LEFT] == nil && node->child[RIGHT] == nil) return text;
        return text + "(" + show(node->child[LEFT]) + "," + show(node->child[RIGHT]) + ")";
    }

    int height(const Node* node) const {
        if (node == nil) return 0;
        return 1 + max(height(node->child[LEFT]), height(node->child[RIGHT]));
    }

    void collect(const Node* node, vector<int>& out) const {
        if (node == nil) return;
        collect(node->child[LEFT], out);
        out.push_back(node->key);
        collect(node->child[RIGHT], out);
    }

    void destroy(Node* node) {
        if (node == nil) return;
        destroy(node->child[LEFT]);
        destroy(node->child[RIGHT]);
        delete node;
    }

public:
    string used;  // the case numbers used by the last insert or erase

    RedBlackTree() {
        nil = new Node{0, BLACK, {nullptr, nullptr}, nullptr};
        root = nil;
    }
    ~RedBlackTree() {
        destroy(root);
        delete nil;
    }
    RedBlackTree(const RedBlackTree&) = delete;
    RedBlackTree& operator=(const RedBlackTree&) = delete;

    int size() const { return total; }
    bool contains(int key) const { return find(key) != nil; }
    int height() const { return height(root); }
    string show() const { return show(root); }
    vector<int> keys() const {  // sorted order
        vector<int> out;
        collect(root, out);
        return out;
    }
    bool isValid() const {  // rules 1 and 3 hold by construction
        return nil->color == BLACK && root->color == BLACK
            && check(root, LLONG_MIN, LLONG_MAX) > 0;
    }

    bool insert(int key) {
        used.clear();
        Node* parent = nil;
        Node* current = root;
        int side = LEFT;
        while (current != nil) {
            if (key == current->key) return false;
            parent = current;
            side = key < current->key ? LEFT : RIGHT;
            current = current->child[side];
        }
        Node* node = new Node{key, RED, {nil, nil}, parent};
        if (parent == nil) root = node;
        else parent->child[side] = node;
        total++;
        insertFix(node);
        return true;
    }

    bool erase(int key) {
        used.clear();
        Node* gone = find(key);
        if (gone == nil) return false;
        if (gone->child[LEFT] != nil && gone->child[RIGHT] != nil) {
            Node* next = gone->child[RIGHT];  // successor: the next larger key
            while (next->child[LEFT] != nil) next = next->child[LEFT];
            gone->key = next->key;
            gone = next;  // now remove a node that has at most one real child
        }
        Node* orphan = gone->child[gone->child[LEFT] != nil ? LEFT : RIGHT];  // may be nil
        replace(gone, orphan);
        if (gone->color == BLACK) eraseFix(orphan);
        delete gone;
        total--;
        return true;
    }
};

void randomTest() {
    mt19937 rng(2024);
    RedBlackTree tree;
    set<int> model;
    for (int step = 0; step < 20000; step++) {
        int key = (int)(rng() % 80) - 40;
        bool adding = rng() % 2 == 0;
        bool got = adding ? tree.insert(key) : tree.erase(key);
        bool want = adding ? model.insert(key).second : model.erase(key) == 1;
        assert(got == want);
        assert(tree.isValid());
        assert(tree.size() == (int)model.size());
        assert(tree.contains(key) == (model.count(key) == 1));
        assert(tree.keys() == vector<int>(model.begin(), model.end()));
    }
}

int main() {
    RedBlackTree tree;
    assert(!tree.erase(7) && tree.show() == "-" && tree.isValid());  // empty tree
    RedBlackTree small;
    for (int key : {10, 20, 30}) small.insert(key);
    assert(small.erase(20) && small.show() == "30B(10R,-)");  // the example
    for (int key : {10, 20, 30, 15, 12, 11, 5, 1}) tree.insert(key);
    assert(tree.show() == "12B(10R(5B(1R,-),11B),20R(15B,30B))");

    struct Step { int key; string cases, after; };
    vector<Step> steps = {
        {1, "", "12B(10R(5B,11B),20R(15B,30B))"},
        {12, "2", "15B(10R(5B,11B),20B(-,30R))"},
        {20, "", "15B(10R(5B,11B),30B)"},
        {30, "12", "10B(5B,15B(11R,-))"},
        {5, "34", "11B(10B,15B)"},
        {10, "2", "11B(-,15R)"},
        {11, "", "15B"},
        {15, "", "-"}};
    for (const Step& step : steps) {
        bool removed = tree.erase(step.key);
        assert(removed);
        assert(tree.used == step.cases);
        assert(tree.show() == step.after);
        assert(tree.isValid());
    }

    for (int key = 1; key <= 1000; key++) tree.insert(key);  // sorted input
    assert(tree.isValid() && tree.height() <= 2 * log2(1001.0));
    assert(!tree.erase(5000) && tree.size() == 1000);  // missing key changes nothing

    randomTest();
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time per search, insert and delete, because each follows one path down and up. O(1) extra space for these three (not counting the `used` log for the tests), O(n) for the tree.

**Edge cases:** deleting from an empty tree; a missing key; a root with one child or none.

**Follow-up:** "You copy the successor's key. Does `std::map` do that?" No. Pointers to other elements must stay valid, so it moves the successor **node** into that place by changing links, and gives it that place's color.

## Common pitfalls

1. **Inserting a black node.** It breaks rule 5 on every path through it, which is hard to repair. Always insert red.
2. **Forgetting `root->color = BLACK` after the insert loop.** Case 1 can climb to the root and leave it red.
3. **Skipping NIL's parent.** Writing `if (fresh != nil) fresh->parent = ...` looks safe. But `eraseFix` starts at a NIL and needs its parent.
4. **Testing for `nullptr` with a sentinel.** `node->child[0] != nullptr` is true for every real node. Compare with `nil`.
5. **Checking the wrong color in delete.** With two children, what matters is the color of the **successor** node that is really removed, not of the node that held the key.
6. **Keeping the old sibling.** Cases 1 and 3 rotate, so `x` gets a new sibling. Read it again.
7. **Painting `S` black in case 4.** `S` must take the old color of `P`. If `P` was red, a black `S` adds one black to every path there.
8. **Testing a map key with `m[key]`.** It inserts the key. Use `m.count(key)`.

## Practice list

- [ ] [Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/) (LeetCode 700, Easy): follow one path down.
- [ ] [Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree/) (LeetCode 701, Medium): the first half of a red-black insert.
- [ ] [Delete Node in a BST](https://leetcode.com/problems/delete-node-in-a-bst/) (LeetCode 450, Medium): practice the successor step.
- [ ] [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) (LeetCode 98, Medium): pass a low and high limit down.
- [ ] [My Calendar I](https://leetcode.com/problems/my-calendar-i/) (LeetCode 729, Medium): a map from start to end, check both neighbors.
- [ ] [Smallest Number in Infinite Set](https://leetcode.com/problems/smallest-number-in-infinite-set/) (LeetCode 2336, Medium): a counter plus a set of numbers added back.
- [ ] [Stock Price Fluctuation](https://leetcode.com/problems/stock-price-fluctuation/) (LeetCode 2034, Medium): a map by time and a multiset of prices.
- [ ] [Data Stream as Disjoint Intervals](https://leetcode.com/problems/data-stream-as-disjoint-intervals/) (LeetCode 352, Hard): merge with the interval on each side.

## Interview questions

<details>
<summary><strong>Q1. What are the rules, and why do they keep the tree short?</strong></summary>

Each node is red or black, the root and the NIL leaves are black, a red node has no red child, and all paths from a node to its NIL leaves have the same number of blacks. Say each path from the root has b black real nodes. No two reds touch, so the height is at most 2b. There are at least 2^b - 1 nodes, so the height is at most 2 log2(n + 1).

</details>

<details>
<summary><strong>Q2. Why is a new node red?</strong></summary>

A black node would give its paths one extra black, and that affects the whole tree. A red node keeps every black count. The only possible problems are a red parent or a red root, and both are local.

</details>

<details>
<summary><strong>Q3. Walk me through the insert repair.</strong></summary>

While the parent is red, I look at the uncle. If it is red, I paint parent and uncle black, the grandparent red, and continue from there. If it is black and the path bends, I first rotate at the parent. Then I recolor, rotate at the grandparent and stop. Finally I paint the root black.

</details>

<details>
<summary><strong>Q4. Why is std::map usually a red-black tree, not a hash table or an AVL tree?</strong></summary>

A map keeps its keys in order, and a hash table cannot. Compared with AVL, a red-black tree does at most 3 rotations per delete. An AVL tree is lower, so it can be a little faster for lookups.

</details>

<details>
<summary><strong>Q5. How is a red-black tree related to a 2-3-4 tree?</strong></summary>

A black node with its red children is one 2-3-4 node with up to three keys. The equal black count means all leaves of the 2-3-4 tree are on one level. A red uncle in insert is a node split. In delete, a black sibling with no red child is a merge, and a sibling with a red child lets you borrow a key.

</details>
