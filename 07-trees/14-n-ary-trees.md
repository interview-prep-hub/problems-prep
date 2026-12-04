# N-ary and General Trees

> **Level:** Beginner · **Priority:** T2 · **Time:** 150 min · **Read first:** [Binary trees from zero](01-binary-tree-from-zero.md), [Tree traversals](02-tree-traversals.md) · **Next:** [More tree types](15-more-tree-types.md)

Folders, company charts and nested lists are trees where a node can have many children. This chapter shows how to store such trees, walk them, and encode them as binary trees.

## Quick revision

- A **general tree** node may have any number of children. In an **N-ary tree** it has at most N.
- A tree with `n >= 1` nodes has exactly `n - 1` edges.
- Storage: **children in a vector** (the default), **left-child right-sibling** (`firstChild` and `nextSibling`), a **parent array** (`parent[i]`, root `-1`), or an **edge list**.
- Edge list: build an adjacency list, pick a root, and never step back to the parent.
- **Preorder:** node, then children from left to right. **Postorder:** children, then node. **Level order:** a queue, one level at a time.
- There is no standard **inorder**, because with three children there is no single "middle".
- DFS is **O(n)**. The loops over children run `n - 1` times in total.
- Iterative preorder: push the children **right to left**. Iterative postorder: do "node, then children right to left", then reverse.
- **Max depth** (counted in nodes): 1 plus the largest child depth. An empty tree gives 0.
- **Diameter** (counted in edges): at each node, add the two longest downward branches.
- **Root of shuffled nodes:** the one that is nobody's child.
- **Encoding as a binary tree:** `left` = first child, `right` = next sibling. It can be undone.
- Under this encoding, preorder stays preorder, and n-ary postorder becomes binary **inorder**.

## How to recognize it

Ask these:

1. Is there one top item, and does every other item have exactly one parent, with no cycles?
2. Can an item have more than two children, or is there no limit?
3. Does the question ask about subtrees, depths, levels, paths or ancestors?

Three yes answers mean a general tree. Then check **the form of the input**. It decides your first lines of code.

| Words or input shape | What it is | First step |
|---|---|---|
| `Node* root` with `vector<Node*> children` | An n-ary tree | DFS or BFS with a loop over the children |
| `manager[i]`, `parent[i]`, "the root has -1" | Parent array | Build children lists, or walk upwards |
| "`n` nodes and `n - 1` edges", "connected", `edges[i] = [a, b]` | A tree with no root chosen | Adjacency list, then DFS or BFS from node 0 |
| "folders", "employees and subordinates" | A hierarchy | One node per item, plus a map from id to node |
| "a list that may contain lists", nested brackets | A tree in disguise: lists are inner nodes, numbers are leaves | Recursion that passes the depth down |
| "size", "sum" or "height" of subtrees | Facts go up | Postorder DFS |
| "level by level" | BFS | Queue, with the level size fixed first |
| "longest path between any two nodes" | Diameter | Combine the two longest branches at each node |
| "store it using only two pointers per node" | Encoding | Left-child right-sibling |

### Which storage to use

`k` is the node's number of children, `h` the tree height.

| You need to | Children vector | Left-child right-sibling | Parent array |
|---|---|---|---|
| List the children of a node | O(k) | O(k) | O(n) |
| Jump to child number `i` | O(1) | O(i) | O(n) |
| Find the parent | O(n), or O(1) with a parent pointer | O(n), or O(1) with a parent pointer | O(1) |
| Add a child | O(1) amortized, at the end | O(1) at the front, O(k) at the end | O(1) amortized, as a new last node |
| Walk up to the root | O(h) with parent pointers | O(h) with parent pointers | O(h) |

### Not this pattern if

| You see | Use instead | Why |
|---|---|---|
| Two children, named `left` and `right` | [Binary trees from zero](01-binary-tree-from-zero.md) | Left and right differ, even when only one exists. |
| A node with two parents, or a cycle, or more than `n - 1` edges | [BFS and DFS](../08-graphs/02-bfs-and-dfs.md) | It is a graph. You need a `visited` set. |
| Groups that merge, "are `a` and `b` connected" | [Union-find](../08-graphs/07-union-find.md) | Also a parent array, but only the grouping matters. |
| Many words that share prefixes | [Trie](13-trie.md) | An n-ary tree where the edge letter chooses the child. |
| Many "lowest common ancestor" or "k-th ancestor" queries | [LCA and binary lifting](../12-advanced-data-structures/09-lca-and-binary-lifting.md) | Walking up one step at a time costs O(h) per query. |
| One answer for **every** node used as the root | [Tree DP](../09-dynamic-programming/11-tree-dp.md) | A new DFS per node is O(n^2). Rerooting reuses work. |

## 1. The idea in plain English

Think of the folders on your computer. A folder holds any number of folders. Every folder sits inside exactly one other folder, except the top one.

The sample tree:

```text
        1          level 0
     /  |  \
    3   2   4      level 1
   / \
  5   6            level 2
```

- Node 1 is the **root**: it has no parent.
- Node 1 has three **children**: 3, 2 and 4, in that order. They are **siblings** of each other.
- Nodes 5, 6, 2 and 4 are **leaves**: they have no children.
- The **subtree** of 3 is node 3 and everything under it: 3, 5 and 6.
- **Depth** is the number of edges from the root down to a node (its "level"). **Height** `h` is the number of levels, here 3. Some problems count depth from 1.

A binary tree has two fixed slots, `left` and `right`. Here a node has a **list** of children. So every "check the left, check the right" in binary tree code becomes **a loop over the list**.

LeetCode writes this tree as `[1,null,3,2,4,null,5,6]`. It is read level by level: first the root, then one group of children for each node in turn, with `null` between groups. So 1 gets `3,2,4`, and 3 gets `5,6`. Empty groups at the end are left out.

### Counting facts

- Each node except the root has one edge to its parent. So `n` nodes have `n - 1` edges.
- So the child lists of all nodes hold `n - 1` entries **in total**.
- A **complete** N-ary tree (levels filled in order, from left to right) fits in an array. From index 0, the children of `i` are the indexes `N*i + 1` to `N*i + N` that are below `n`, and the parent of `i > 0` is `(i - 1) / N`.

## 2. Children in a vector

Each node holds a value and a `vector` of child pointers. This class also keeps a `parent` pointer, to remove or move a node. Below, trees are written as `value(children)`.

```text
operation        tree afterwards
(start)          empty
add(null, 1)     1
add(1, 3)        1(3)
add(1, 2)        1(3 2)
add(1, 4)        1(3 2 4)
add(3, 5)        1(3(5) 2 4)
add(3, 6)        1(3(5 6) 2 4)
move(3, 4)       1(2 4(3(5 6)))
move(3, 5)       refused: 5 is under 3
remove(3)        1(2 4)
remove(1)        empty
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class NaryTree {
public:
    struct Node {
        int val;
        Node* parent;
        vector<Node*> children;
    };

    NaryTree() = default;
    NaryTree(const NaryTree&) = delete;  // a copy would delete nodes twice
    NaryTree& operator=(const NaryTree&) = delete;
    ~NaryTree() { destroy(root); }

    // Adds a last child. A null parent creates the root, which only an empty tree allows.
    Node* add(Node* parent, int val) {
        if (!parent && root) return nullptr;
        Node* node = new Node{val, parent, {}};
        if (parent) parent->children.push_back(node);
        else root = node;
        count++;
        return node;
    }

    Node* find(int val) const { return find(root, val); }  // first match in preorder

    // Deletes node and everything under it. node is null or belongs to this tree.
    void remove(Node* node) {
        if (!node) return;
        if (node->parent) detach(node);
        else root = nullptr;
        count -= destroy(node);
    }

    // Moves node, with its subtree, to the end of newParent's children.
    bool move(Node* node, Node* newParent) {
        if (!node || !newParent) return false;
        for (Node* up = newParent; up; up = up->parent)
            if (up == node) return false;  // would create a cycle (this also protects the root)
        detach(node);
        node->parent = newParent;
        newParent->children.push_back(node);
        return true;
    }

    int size() const { return count; }
    string show() const { return root ? show(root) : "empty"; }

private:
    Node* root = nullptr;
    int count = 0;

    static void detach(Node* node) {
        vector<Node*>& list = node->parent->children;
        list.erase(std::find(list.begin(), list.end(), node));
    }
    static int destroy(Node* node) {  // children first; returns how many nodes were deleted
        if (!node) return 0;
        int removed = 1;
        for (Node* child : node->children) removed += destroy(child);
        delete node;
        return removed;
    }
    static Node* find(Node* node, int val) {
        if (!node || node->val == val) return node;
        for (Node* child : node->children)
            if (Node* hit = find(child, val)) return hit;
        return nullptr;
    }
    static string show(const Node* node) {
        string out = to_string(node->val);
        if (node->children.empty()) return out;
        out += "(";
        for (const Node* child : node->children) out += show(child) + " ";
        out.back() = ')';  // replace the last space
        return out;
    }
};

int main() {
    NaryTree tree;
    assert(tree.show() == "empty" && tree.find(1) == nullptr);
    auto* one = tree.add(nullptr, 1);
    auto* three = tree.add(one, 3);
    auto* two = tree.add(one, 2);
    auto* four = tree.add(one, 4);
    auto* five = tree.add(three, 5);
    tree.add(three, 6);
    assert(tree.show() == "1(3(5 6) 2 4)" && tree.size() == 6);
    assert(tree.add(nullptr, 9) == nullptr);  // a second root is refused
    assert(tree.find(6)->parent == three && tree.find(9) == nullptr);

    assert(tree.move(three, four));
    assert(tree.show() == "1(2 4(3(5 6)))");
    assert(!tree.move(three, five));  // under its own child
    assert(!tree.move(one, two));     // the root cannot move

    tree.remove(three);
    assert(tree.show() == "1(2 4)" && tree.size() == 3);
    tree.remove(one);
    assert(tree.show() == "empty" && tree.size() == 0);
    cout << "All tests passed\n";
}
```

Costs for `n` nodes, height `h` and `k` siblings: `add` is O(1) amortized. `find` is O(n). `remove` is O(s + k) for a subtree of `s` nodes. `move` is O(h + k): a walk up, then one erase. The recursive helpers use O(h) stack space.

## 3. Traversals

A **traversal** visits every node once.

| Order | Rule | On the sample tree | Typical use |
|---|---|---|---|
| Preorder | Node first, then each child subtree | `1 3 5 6 2 4` | Copy, print with indents, pass facts **down** |
| Postorder | Each child subtree first, then the node | `5 6 3 2 4 1` | Sizes, heights, deleting: pass facts **up** |
| Level order | Level 0, then level 1, and so on | `[1] [3 2 4] [5 6]` | Depths, "nearest" questions |

Preorder and postorder come from one recursive walk. Record the value **before** the loop over the children, or **after** it:

```cpp compile
struct Node { int val; vector<Node*> children; };

void walk(const Node* node, vector<int>& pre, vector<int>& post) {
    if (!node) return;
    pre.push_back(node->val);  // before the children: preorder
    for (const Node* child : node->children) walk(child, pre, post);
    post.push_back(node->val);  // after the children: postorder
}
```

The walk takes O(n) time ([Q1](#interview-questions) says why) and O(h) stack space.

## 4. Left-child right-sibling

Now give every node exactly **two** links: `firstChild` (its leftmost child) and `nextSibling` (the next child of the same parent). The children of a node become a linked list.

```text
1
|                  down  = firstChild
3 -> 2 -> 4        right = nextSibling
|
5 -> 6
```

Every node now has a fixed size. The price: reaching child number `i` means following `i` links. The code links the nodes of a `vector` by index, so it never calls `new`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SiblingTree {
    struct Node {
        int val;
        int firstChild = -1;
        int nextSibling = -1;
    };
    vector<Node> nodes;  // the index in this vector is the node id; the root is 0

public:
    explicit SiblingTree(int rootValue) { nodes.push_back({rootValue}); }

    // Adds a last child of parent (a valid id) and returns the new id.
    int addChild(int parent, int val) {
        int id = (int)nodes.size();
        nodes.push_back({val});
        int* link = &nodes[parent].firstChild;  // taken after push_back, which may move the nodes
        while (*link != -1) link = &nodes[*link].nextSibling;
        *link = id;
        return id;
    }

    // Unlinks child and its subtree. The slots stay unused in the vector.
    bool removeChild(int parent, int child) {
        int* link = &nodes[parent].firstChild;
        while (*link != -1 && *link != child) link = &nodes[*link].nextSibling;
        if (*link == -1) return false;  // not a child of this parent
        *link = nodes[child].nextSibling;
        nodes[child].nextSibling = -1;
        return true;
    }

    string show(int id = 0) const {
        string out = to_string(nodes[id].val);
        int c = nodes[id].firstChild;
        if (c == -1) return out;
        out += "(";
        for (; c != -1; c = nodes[c].nextSibling) out += show(c) + " ";
        out.back() = ')';
        return out;
    }
};

int main() {
    SiblingTree tree(1);
    assert(tree.show() == "1");
    int three = tree.addChild(0, 3);
    assert(tree.show() == "1(3)");  // 1.firstChild = 3
    int two = tree.addChild(0, 2);
    assert(tree.show() == "1(3 2)");  // 3.nextSibling = 2
    int four = tree.addChild(0, 4);
    assert(tree.show() == "1(3 2 4)");  // 2.nextSibling = 4
    int five = tree.addChild(three, 5);
    assert(tree.show() == "1(3(5) 2 4)");  // 3.firstChild = 5
    tree.addChild(three, 6);
    assert(tree.show() == "1(3(5 6) 2 4)");  // 5.nextSibling = 6
    assert(!tree.removeChild(0, five));  // a grandchild is not a child

    assert(tree.removeChild(0, two) && tree.show() == "1(3(5 6) 4)");  // 3.nextSibling = 4
    assert(tree.removeChild(0, three) && tree.show() == "1(4)");       // 1.firstChild = 4
    assert(tree.removeChild(0, four) && tree.show() == "1");           // 1.firstChild = none
    cout << "All tests passed\n";
}
```

`addChild` and `removeChild` are O(k) for `k` children, because they follow the sibling list.

## 5. Parent arrays

A parent array stores one number per node: `parent[i]` is the parent of node `i`.

```text
index:    0   1   2   3   4   5          0
parent:  -1   0   0   2   2   4         / \
                                       1   2
                                          / \
                                         3   4
                                             |
                                             5
```

To **go down**, first build children lists. To **go up**, follow `parent` until `-1`. Adding a node is one `push_back`. Moving a subtree is one assignment, `parent[x] = y`, but `y` must not be inside the subtree of `x`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<vector<int>> childLists(const vector<int>& parent) {
    vector<vector<int>> children(parent.size());
    for (int i = 0; i < (int)parent.size(); i++)
        if (parent[i] != -1) children[parent[i]].push_back(i);
    return children;
}

// The depth of every node, or {} if the array does not describe one tree.
vector<int> depthsFromParents(const vector<int>& parent) {
    int n = (int)parent.size();
    vector<int> order, depth(n, 0);
    for (int i = 0; i < n; i++) {
        if (parent[i] < -1 || parent[i] >= n) return {};
        if (parent[i] == -1) order.push_back(i);  // a root
    }
    if (order.size() != 1) return {};
    vector<vector<int>> children = childLists(parent);
    for (int head = 0; head < (int)order.size(); head++)  // BFS from the root
        for (int child : children[order[head]]) {
            depth[child] = depth[order[head]] + 1;
            order.push_back(child);
        }
    if ((int)order.size() != n) return {};  // the nodes not reached lead into a cycle
    return depth;
}

int main() {
    vector<int> parent = {-1, 0, 0, 2, 2, 4};
    vector<int> depth = depthsFromParents(parent);
    assert((depth == vector<int>{0, 1, 1, 2, 2, 3}));
    assert((childLists(parent)[2] == vector<int>{3, 4}));
    assert((depthsFromParents({2, -1, 1}) == vector<int>{2, 0, 1}));  // any index order
    assert(depthsFromParents({-1, 2, 1}).empty());  // nodes 1 and 2 form a cycle
    assert(depthsFromParents({-1, -1}).empty());    // two roots
    cout << "All tests passed\n";
}
```

Both functions are O(n) time and space. If a problem promises `parent[i] < i`, start every size at 1 and run `size[parent[i]] += size[i]` from the last index down to 1. This gives all subtree sizes.

## 6. Edge lists: rooting a tree

Many problems give `n` nodes and `n - 1` undirected edges. You choose a **root**, and then every direction is decided: the neighbor you came from is the parent, and the other neighbors are children.

`edges = [[2,0], [1,0], [3,2], [2,4], [5,4]]`, root 0. The adjacency list (the neighbors of each node, in input order) is: `0: 2 1`, `1: 0`, `2: 0 3 4`, `3: 2`, `4: 2 5`, `5: 4`.

| Take node | New children (every neighbor but its parent) | `order` afterwards |
|---|---|---|
| 0 | 2, 1 | `0 2 1` |
| 2 | 3, 4 | `0 2 1 3 4` |
| 1, then 3 | none | `0 2 1 3 4` |
| 4 | 5 | `0 2 1 3 4 5` |
| 5 | none | `0 2 1 3 4 5` |

The result is the tree of section 5. In `order`, every parent comes before its children. So **reading `order` backwards** handles children first, like a postorder, with no recursion.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Rooted {
    vector<int> parent, depth, order, size;
};

// edges must form a tree on the nodes 0..n-1, with n >= 1.
Rooted rootTree(int n, const vector<vector<int>>& edges, int root) {
    vector<vector<int>> adj(n);
    for (const auto& e : edges) {
        adj[e[0]].push_back(e[1]);
        adj[e[1]].push_back(e[0]);
    }
    Rooted t{vector<int>(n, -1), vector<int>(n, 0), {root}, vector<int>(n, 1)};
    for (int head = 0; head < (int)t.order.size(); head++) {  // order doubles as the queue
        int node = t.order[head];
        for (int next : adj[node]) {
            if (next == t.parent[node]) continue;  // in a tree this is the only way back
            t.parent[next] = node;
            t.depth[next] = t.depth[node] + 1;
            t.order.push_back(next);
        }
    }
    for (int i = n - 1; i > 0; i--)  // children are finished before their parent is read
        t.size[t.parent[t.order[i]]] += t.size[t.order[i]];
    return t;
}

int main() {
    vector<vector<int>> edges = {{2, 0}, {1, 0}, {3, 2}, {2, 4}, {5, 4}};
    Rooted a = rootTree(6, edges, 0);
    assert((a.parent == vector<int>{-1, 0, 0, 2, 2, 4}));
    assert((a.depth == vector<int>{0, 1, 1, 2, 2, 3}));
    assert((a.order == vector<int>{0, 2, 1, 3, 4, 5}));
    assert((a.size == vector<int>{6, 1, 4, 1, 2, 1}));
    assert((rootTree(6, edges, 5).parent == vector<int>{2, 0, 4, 2, 5, -1}));  // another root
    assert((rootTree(1, {}, 0).size == vector<int>{1}));
    cout << "All tests passed\n";
}
```

This is O(n) time and space. A recursive `dfs(node, parent)` also works, but a long chain can overflow the stack.

**Is it really a tree?** It is exactly when there are `n - 1` edges and all `n` nodes are connected. Check this if the problem does not promise it. On other graphs the code can loop forever, crash or give wrong answers.

## 7. An n-ary tree as a binary tree

Take the two links of section 4 and rename them: `firstChild` becomes `left`, and `nextSibling` becomes `right`. The result is a binary tree.

```text
   n-ary tree           binary tree
        1                    1
     /  |  \                /
    3   2   4              3
   / \                    / \
  5   6                  5   2
                          \    \
                           6    4
```

- A `left` edge goes down one level of the n-ary tree. A `right` edge stays on the same level.
- The root has no sibling, so the binary root has no right child.
- Preorder gives `1 3 5 6 2 4` in both trees.
- **Inorder** of the binary tree gives `5 6 3 2 4 1`, the **postorder** of the n-ary tree.

A **forest** (separate trees) fits too: link the roots by `right`. [P8](#p8-encode-n-ary-tree-to-binary-tree-leetcode-431-hard-premium) codes one tree.

## 8. Solved problems

LeetCode 429, 431, 559, 589, 590 and 1522 allow up to 10^4 nodes with height at most 1000. So recursion is safe there.

### P1. N-ary Tree Preorder Traversal ([LeetCode 589](https://leetcode.com/problems/n-ary-tree-preorder-traversal/), Easy)

**Problem:** Return the values of an n-ary tree in preorder.

**Example:** the sample tree gives `[1,3,5,6,2,4]`: each node comes before its children.

**Pattern:** Tree DFS

**How to recognize it:** The word "preorder" names the order. Section 3 solves it by recursion, so expect the follow-up "use a loop".

**Key idea:** A stack gives back the last item first. So push the children **from right to left**, and the leftmost child is handled next, together with its whole subtree.

**Dry run:**

| Pop | Push, in this order | Stack (top is on the right) | Output |
|---|---|---|---|
| 1 | 4, 2, 3 | `4 2 3` | `1` |
| 3 | 6, 5 | `4 2 6 5` | `1 3` |
| 5 | none | `4 2 6` | `1 3 5` |
| 6 | none | `4 2` | `1 3 5 6` |
| 2 | none | `4` | `1 3 5 6 2` |
| 4 | none | empty | `1 3 5 6 2 4` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {  // LeetCode defines Node
    int val;
    vector<Node*> children = {};
};

class Solution {
public:
    vector<int> preorder(Node* root) {
        vector<int> result;
        if (!root) return result;
        vector<Node*> pending = {root};  // used as a stack
        while (!pending.empty()) {
            Node* node = pending.back();
            pending.pop_back();
            result.push_back(node->val);
            // right to left, so that the leftmost child is on top
            for (int i = (int)node->children.size() - 1; i >= 0; i--)
                pending.push_back(node->children[i]);
        }
        return result;
    }
};

int main() {
    Node n5{5}, n6{6}, n3{3, {&n5, &n6}}, n2{2}, n4{4}, n1{1, {&n3, &n2, &n4}};
    Solution s;
    assert((s.preorder(&n1) == vector<int>{1, 3, 5, 6, 2, 4}));
    assert(s.preorder(nullptr).empty());
    Node c{9}, b{8, {&c}}, a{7, {&b}};  // a chain
    assert((s.preorder(&a) == vector<int>{7, 8, 9}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is pushed and popped once. O(n) space: a root with many children puts them all on the stack.

### P2. N-ary Tree Postorder Traversal ([LeetCode 590](https://leetcode.com/problems/n-ary-tree-postorder-traversal/), Easy)

**Problem:** Return the values of an n-ary tree in postorder.

**Example:** the sample tree gives `[5,6,3,2,4,1]`: each node comes after its children.

**Pattern:** Tree DFS

**How to recognize it:** "Postorder", or any task where a node must wait for all its children.

**Key idea:** Read postorder backwards: `1 4 2 3 6 5`. That is "node first, then children from **right to left**". The loop of P1 produces it if you push the children left to right. Then reverse the list.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int val;
    vector<Node*> children = {};
};

class Solution {
public:
    vector<int> postorder(Node* root) {
        vector<int> result;
        if (!root) return result;
        vector<Node*> pending = {root};
        while (!pending.empty()) {
            Node* node = pending.back();
            pending.pop_back();
            result.push_back(node->val);
            for (Node* child : node->children) pending.push_back(child);  // rightmost on top
        }
        reverse(result.begin(), result.end());  // node-right-left backwards is postorder
        return result;
    }
};

int main() {
    Node n5{5}, n6{6}, n3{3, {&n5, &n6}}, n2{2}, n4{4}, n1{1, {&n3, &n2, &n4}};
    Solution s;
    assert((s.postorder(&n1) == vector<int>{5, 6, 3, 2, 4, 1}));
    assert(s.postorder(nullptr).empty());
    Node c{9}, b{8, {&c}}, a{7, {&b}};
    assert((s.postorder(&a) == vector<int>{9, 8, 7}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each node is pushed and popped once and the list is reversed once. O(n) space for the stack.

### P3. Maximum Depth of N-ary Tree ([LeetCode 559](https://leetcode.com/problems/maximum-depth-of-n-ary-tree/), Easy)

**Problem:** Return the number of **nodes** on the longest path from the root down to a leaf.

**Example:** the sample tree gives `3`, for example the path `1, 3, 5`.

**Pattern:** Tree DFS

**How to recognize it:** The answer for a node follows from the answers of its child subtrees.

**Key idea:** A node's answer is 1 plus the largest answer among its children. At a leaf the loop does nothing, so the result is 1.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int val;
    vector<Node*> children = {};
};

class Solution {
public:
    int maxDepth(Node* root) {
        if (!root) return 0;
        int deepest = 0;  // stays 0 at a leaf
        for (Node* child : root->children) deepest = max(deepest, maxDepth(child));
        return deepest + 1;
    }
};

int main() {
    Node n5{5}, n6{6}, n3{3, {&n5, &n6}}, n2{2}, n4{4}, n1{1, {&n3, &n2, &n4}};
    Solution s;
    assert(s.maxDepth(&n1) == 3);
    assert(s.maxDepth(nullptr) == 0);
    assert(s.maxDepth(&n2) == 1);
    Node c{9}, b{8, {&c}}, leaf{6}, a{7, {&leaf, &b}};  // the deep branch is last
    assert(s.maxDepth(&a) == 3);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with one call per node. O(h) stack space.

**Follow-up:** *"Minimum depth?"* BFS, and stop at the first leaf.

### P4. N-ary Tree Level Order Traversal ([LeetCode 429](https://leetcode.com/problems/n-ary-tree-level-order-traversal/), Medium)

**Problem:** Return the values grouped by level, from the top down, each level from left to right.

**Example:** the sample tree gives `[[1],[3,2,4],[5,6]]`.

**Pattern:** Tree BFS

**How to recognize it:** "Level order": the output has one list per depth.

**Key idea:** A queue serves nodes in the order they joined. At the start of a round it holds exactly one level. Save that size, and take that many nodes.

**Dry run:**

| Round | Queue at the start | Size | Level recorded | Queue at the end |
|---|---|---|---|---|
| 1 | `1` | 1 | `[1]` | `3 2 4` |
| 2 | `3 2 4` | 3 | `[3,2,4]` | `5 6` |
| 3 | `5 6` | 2 | `[5,6]` | empty |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int val;
    vector<Node*> children = {};
};

class Solution {
public:
    vector<vector<int>> levelOrder(Node* root) {
        vector<vector<int>> levels;
        if (!root) return levels;
        queue<Node*> waiting;
        waiting.push(root);
        while (!waiting.empty()) {
            int levelSize = (int)waiting.size();  // saved: the children below are the next level
            levels.push_back({});
            for (int i = 0; i < levelSize; i++) {
                Node* node = waiting.front();
                waiting.pop();
                levels.back().push_back(node->val);
                for (Node* child : node->children) waiting.push(child);
            }
        }
        return levels;
    }
};

int main() {
    Node n5{5}, n6{6}, n3{3, {&n5, &n6}}, n2{2}, n4{4}, n1{1, {&n3, &n2, &n4}};
    Solution s;
    assert((s.levelOrder(&n1) == vector<vector<int>>{{1}, {3, 2, 4}, {5, 6}}));
    assert(s.levelOrder(nullptr).empty());
    Node x{8}, y{9}, p{6, {&x}}, q{7, {&y}}, r{5, {&p, &q}};  // cousins share a level
    assert((s.levelOrder(&r) == vector<vector<int>>{{5}, {6, 7}, {8, 9}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time. O(n) space for the queue and the result.

### P5. Nested List Weight Sum ([LeetCode 339](https://leetcode.com/problems/nested-list-weight-sum/), Medium, Premium)

**Problem:** Each item of a list is an integer or another list. Return the sum of every integer times its depth. Items of the outer list have depth 1.

**Example:** `[1,[4,[6]]]` gives `1*1 + 4*2 + 6*3 = 27`.

**Pattern:** Tree DFS

**How to recognize it:** "A list may contain lists" is recursive, so the data is a tree. A list is a node with any number of children, and an integer is a leaf.

**Key idea:** Pass the depth **down**. Add `value * depth` for an integer. For a list, recurse with `depth + 1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Stand-in for LeetCode's interface. Do not submit it.
class NestedInteger {
    bool single = false;
    int value = 0;
    vector<NestedInteger> items;

public:
    NestedInteger(int v) : single(true), value(v) {}
    NestedInteger(initializer_list<NestedInteger> list) : items(list) {}
    bool isInteger() const { return single; }
    int getInteger() const { return value; }
    const vector<NestedInteger>& getList() const { return items; }
};

class Solution {
public:
    int depthSum(vector<NestedInteger>& nestedList) { return sum(nestedList, 1); }

private:
    int sum(const vector<NestedInteger>& list, int depth) {
        int total = 0;
        for (const NestedInteger& item : list) {
            if (item.isInteger()) total += item.getInteger() * depth;
            else total += sum(item.getList(), depth + 1);
        }
        return total;
    }
};

int main() {
    Solution s;
    vector<NestedInteger> a = {1, {4, {6}}};
    assert(s.depthSum(a) == 27);
    vector<NestedInteger> b = {{1, 1}, 2, {1, 1}};
    assert(s.depthSum(b) == 10);  // four 1s at depth 2, one 2 at depth 1
    vector<NestedInteger> c = {-3, 0};
    assert(s.depthSum(c) == -3);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, where `n` counts all integers and all lists. O(d) stack space for nesting depth `d`.

**Follow-up:** *"Give the deepest integers weight 1"* ([LeetCode 364](https://leetcode.com/problems/nested-list-weight-sum-ii/)). First find the largest depth `m` of any integer. Then use the weight `m - depth + 1`.

### P6. Find Root of N-Ary Tree ([LeetCode 1506](https://leetcode.com/problems/find-root-of-n-ary-tree/), Medium, Premium)

**Problem:** You get all the nodes of one n-ary tree in an array, in any order. All values are different. Return the root.

**Example:** the nodes `[5, 3, 2, 1, 6, 4]` of the sample tree give node `1`.

**Pattern:** Bit manipulation

**How to recognize it:** The root is in **no** child list. So in "the array plus all child lists", the root appears once and every other node twice. That is an XOR signal.

**Brute force:** Search all child lists for each node: O(n^2) time. A hash set of all children gives O(n) time on average, with O(n) space.

**Key idea:** XOR every node's value, and also every child's value. With XOR (`^`) the order does not matter, `x ^ x = 0` and `x ^ 0 = x`. So a non-root value goes in twice and cancels. Only the root's value stays. See [bit manipulation](../05-core-patterns/17-bit-manipulation.md).

**Dry run:** the nodes put in `5 3 2 1 6 4`, and the child lists put in `5 6 3 2 4`. The pairs cancel, and `1` is left.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int val;
    vector<Node*> children = {};
};

class Solution {
public:
    Node* findRoot(vector<Node*> tree) {
        int rootValue = 0;
        for (Node* node : tree) {
            rootValue ^= node->val;  // every node goes in here once
            for (Node* child : node->children) rootValue ^= child->val;  // all but the root: twice
        }
        for (Node* node : tree)
            if (node->val == rootValue) return node;
        return nullptr;  // only for an empty array
    }
};

int main() {
    Node n5{5}, n6{6}, n3{3, {&n5, &n6}}, n2{2}, n4{4}, n1{1, {&n3, &n2, &n4}};
    Solution s;
    assert(s.findRoot({&n5, &n3, &n2, &n1, &n6, &n4}) == &n1);
    Node only{42};
    assert(s.findRoot({&only}) == &only);
    Node zeroChild{7}, zero{0, {&zeroChild}};  // the root value 0 also works
    assert(s.findRoot({&zeroChild, &zero}) == &zero);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for `n` nodes and `n - 1` child entries. O(1) extra space.

**Follow-up:** *"What if values repeat?"* XOR the node **addresses**, converted to `uintptr_t`, because addresses are unique.

### P7. Diameter of N-Ary Tree ([LeetCode 1522](https://leetcode.com/problems/diameter-of-n-ary-tree/), Medium, Premium)

**Problem:** Return the **diameter**: the number of **edges** on the longest path between any two nodes. The path does not have to pass through the root.

**Example:** in the tree `1(2(3(5) 4(6)))` the answer is `4`, the path `5, 3, 2, 4, 6`.

**Pattern:** Tree DP

**How to recognize it:** "Longest path between any two nodes". Every path has one highest node, where it goes down through at most two different children.

**Brute force:** A search from every node: O(n^2) time.

**Key idea:** Each call **returns** the number of nodes on its longest downward branch, because a parent can extend only one branch. It **records** the sum of its two largest child results: the longest path that turns here. A child result of `d` nodes means `d` edges.

**Dry run:** on the example, in the order the calls finish.

| Node | Child results | Two largest | Path turning here | `best` | Returns |
|---|---|---|---|---|---|
| 5 | none | 0, 0 | 0 | 0 | 1 |
| 3 | 1 | 1, 0 | 1 | 1 | 2 |
| 6 | none | 0, 0 | 0 | 1 | 1 |
| 4 | 1 | 1, 0 | 1 | 1 | 2 |
| 2 | 2, 2 | 2, 2 | 4 | 4 | 3 |
| 1 | 3 | 3, 0 | 3 | 4 | 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int val;
    vector<Node*> children = {};
};

class Solution {
public:
    int diameter(Node* root) {
        int best = 0;
        branch(root, best);
        return best;
    }

private:
    // Number of nodes on the longest way down from node.
    int branch(Node* node, int& best) {
        if (!node) return 0;
        int first = 0, second = 0;  // the two largest child results
        for (Node* child : node->children) {
            int d = branch(child, best);
            if (d > first) {
                second = first;
                first = d;
            } else {
                second = max(second, d);
            }
        }
        best = max(best, first + second);
        return first + 1;
    }
};

int main() {
    Solution s;
    Node n5{5}, n6{6}, n3{3, {&n5}}, n4{4, {&n6}}, n2{2, {&n3, &n4}}, n1{1, {&n2}};
    assert(s.diameter(&n1) == 4);  // the path avoids the root
    Node a{5}, b{6}, c{3, {&a, &b}}, d{2}, e{4}, f{1, {&c, &d, &e}};
    assert(s.diameter(&f) == 3);  // 5, 3, 1, 2
    Node z{3}, y{2, {&z}}, x{1, {&y}};  // a chain: only one branch
    assert(s.diameter(&x) == 2 && s.diameter(&z) == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: each node and edge is handled once. O(h) stack space.

### P8. Encode N-ary Tree to Binary Tree ([LeetCode 431](https://leetcode.com/problems/encode-n-ary-tree-to-binary-tree/), Hard, Premium)

**Problem:** Write `encode`, which turns an n-ary tree into a binary tree, and `decode`, which gets the original back. The two functions must not keep state between calls.

**Example:** the sample tree becomes the binary tree of section 7.

**Pattern:** Tree construction

**How to recognize it:** Many children must fit into two pointers: "my first child" and "my next sibling".

**Key idea:** `left` starts the child list, and `right` continues it. The variable `link` holds the address of the empty pointer that gets the next child.

**Dry run:** at node 1, `link` is `1.left` and gets 3, then `3.right` gets 2, then `2.right` gets 4. Inside the call for 3, `3.left` gets 5 and `5.right` gets 6.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int val;
    vector<Node*> children = {};
};

struct TreeNode {
    int val;
    TreeNode* left = nullptr;
    TreeNode* right = nullptr;
    TreeNode(int x) : val(x) {}
};

class Codec {
public:
    TreeNode* encode(Node* root) {
        if (!root) return nullptr;
        TreeNode* result = new TreeNode(root->val);
        TreeNode** link = &result->left;  // where the next child must be attached
        for (Node* child : root->children) {
            *link = encode(child);  // child->right is still empty
            link = &(*link)->right;
        }
        return result;
    }

    Node* decode(TreeNode* root) {
        if (!root) return nullptr;
        Node* result = new Node{root->val};
        for (TreeNode* c = root->left; c; c = c->right) result->children.push_back(decode(c));
        return result;
    }
};

bool same(const Node* a, const Node* b) {
    if (!a || !b) return a == b;
    if (a->val != b->val || a->children.size() != b->children.size()) return false;
    for (int i = 0; i < (int)a->children.size(); i++)
        if (!same(a->children[i], b->children[i])) return false;
    return true;
}

int main() {
    Node n5{5}, n6{6}, n3{3, {&n5, &n6}}, n2{2}, n4{4}, n1{1, {&n3, &n2, &n4}};
    Codec codec;
    TreeNode* b = codec.encode(&n1);
    assert(b->val == 1 && !b->right && b->left->val == 3);
    assert(b->left->right->val == 2 && b->left->right->right->val == 4);
    assert(b->left->left->val == 5 && b->left->left->right->val == 6);
    assert(same(codec.decode(b), &n1));  // not freed: a tiny test
    assert(codec.encode(nullptr) == nullptr && codec.decode(nullptr) == nullptr);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time each way. O(h) stack space, where `h` is the height of the **n-ary** tree, because siblings are handled by a loop. The new tree takes O(n) space.

## Common pitfalls

1. **Forgetting the empty tree.** `root->children` on a null root crashes. Check `!root` first.
2. **Pushing children left to right in an iterative preorder.** The stack reverses them. Push from right to left.
3. **Using `waiting.size()` in the level loop condition.** The size changes while you push children. Save it first.
4. **Walking an edge list without skipping the parent.** The edge back to the parent sends you up and down forever.
5. **Returning the whole diameter to the parent.** A path that already turned cannot be extended. Return one branch, and record the two-branch sum.

## Practice list

- [ ] [Employee Importance](https://leetcode.com/problems/employee-importance/) (LeetCode 690, Medium): map each id to its record, then DFS.
- [ ] [Time Needed to Inform All Employees](https://leetcode.com/problems/time-needed-to-inform-all-employees/) (LeetCode 1376, Medium): a parent array; find the slowest path down from the head.
- [ ] [Minimum Time to Collect All Apples in a Tree](https://leetcode.com/problems/minimum-time-to-collect-all-apples-in-a-tree/) (LeetCode 1443, Medium): walk an edge (there and back) only if an apple lies below it.
- [ ] [Tree Diameter](https://leetcode.com/problems/tree-diameter/) (LeetCode 1245, Medium, Premium): P7 on an edge list.
- [ ] [Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/) (LeetCode 310, Medium): remove leaves layer by layer until 1 or 2 nodes are left.

## Interview questions

<details>
<summary><strong>Q1. There is a loop inside the recursion. Why is DFS still O(n)?</strong></summary>

There is one call per node, and all the loops together visit the `n - 1` child entries once each. So the total is O(n), even if one node has almost all the children.

</details>

<details>
<summary><strong>Q2. Why is there no inorder traversal for an n-ary tree?</strong></summary>

Inorder means "left subtree, node, right subtree". With three or more children, the node could go in several places, and no rule is standard.

</details>

<details>
<summary><strong>Q3. You walk a tree given as undirected edges. Why do you not need a visited array?</strong></summary>

A tree has exactly one path between two nodes. So when you process a node, only its parent was seen before, and skipping it is enough. If the input may not be a tree, you need a visited array.

</details>

<details>
<summary><strong>Q4. Why are the two longest branches enough for the diameter?</strong></summary>

Every path has one highest node. From there it goes down through at most two children. For the longest path, take the two deepest child subtrees.

</details>
