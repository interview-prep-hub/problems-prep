# Trie (Prefix Tree)

> **Level:** Intermediate · **Priority:** T1 · **Time:** 270 min · **Read first:** [Binary trees from zero](01-binary-tree-from-zero.md), [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) · **Next:** [N-ary and general trees](14-n-ary-trees.md)

A trie is a tree that stores many words so that words with the same start share the same path. It answers "does any word start with this?" in time that depends on the length of the question, not on the number of words.

## Quick revision

- A **prefix** is the start of a word: `ca` is a prefix of `cat`. A word is a prefix of itself.
- Each edge is one character. A node stands for the string spelled from the root to it.
- Each node needs a **word end mark**. Without it you cannot tell a stored word from a mere prefix.
- Insert, search and startsWith take O(L) time for a string of length L (array children).
- **Array children** (26 slots) are fast and keep letter order. **Map children** save memory for large or unknown alphabets.
- Keep a **pass count** in each node to count words with a prefix, and to delete safely.
- **Delete:** lower the counts along the path, and remove a node when its pass count reaches 0.
- **Wildcard** (`.` matches any letter): try every child with a DFS (depth-first search).
- **Autocomplete:** walk to the prefix node, then DFS below it in letter order.
- **Many words in a grid:** walk the trie and the grid together, and stop when the child is missing.
- **Maximum XOR:** store numbers bit by bit from the highest bit. At each bit, prefer the opposite bit.
- A **compressed trie** (radix tree) merges single-child chains into one edge.

## How to recognize it

Ask these three questions. If all answers are yes, think of a trie.

1. Are the keys **sequences**: strings, the bits of numbers, or the digits of numbers?
2. Do you build the answer **one position at a time**, asking "which keys still match what I have so far?"
3. Are there so many keys or queries that checking every key each time is too slow?

| Words in the problem | What they tell you |
|---|---|
| "starts with", "has the prefix" | The basic trie |
| "number of words (or sum of values) with this prefix" | Keep a count or a total in each node |
| "after each character is typed, suggest" | Autocomplete: one step down per typed letter |
| "replace with the shortest root" | Walk down and stop at the first word end |
| "built one character at a time by other words" | Walk only through word end nodes |
| "`.` can match any letter" | Trie plus DFS over all children |
| "find all words from the list in the board" | Trie plus backtracking |
| "made of other words in the list" | Trie plus DP (dynamic programming) over start positions |
| "has this prefix and this suffix" | Insert combined keys such as `suffix{word` |
| "concatenation of two words is a palindrome" | Trie (or hash map) of reversed words |
| "maximum XOR", "XOR less than k" over pairs or subarrays | Bitwise trie |
| "k-th in lexicographical (dictionary) order" among 1 to n | Walk the tree of digits, skip subtrees |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Only "is this exact word stored?" | [Hash set](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) | O(L) on average, less code and usually less memory |
| A fixed word list and only prefix lookups | [Sorting and binary search](../04-sorting-searching/06-binary-search-basics.md) | Words with one prefix sit next to each other after sorting |
| One pattern searched inside one long text | [KMP](../10-string-algorithms/02-kmp.md) | A trie matches from the start of a key, not at every text position |
| Many patterns searched inside a long text or stream | [Aho-Corasick](../10-string-algorithms/05-aho-corasick.md) | It adds failure links to a trie, so the text is read once |
| Any substring of one long text | [Suffix arrays](../10-string-algorithms/06-suffix-arrays-and-lcp.md) | A trie of every suffix is too big |
| XOR of a **subarray** equals k | [Prefix XOR and a hash map](../05-core-patterns/06-prefix-sums.md) | You need one exact partner, not the best one |
| Largest XOR of **any chosen subset** | [XOR basis](../11-math-geometry-games/09-gaussian-elimination-and-xor-basis.md) | A trie compares two values, not whole subsets |

## 1. The idea in plain English

Think of contact search on a phone: each typed letter narrows the list.

Store the words `to`, `tea`, `ten`, `in` and `inn`:

```text
          (root)
         /      \
        t        i
       / \        \
      o*  e        n*
         / \        \
        a*  n*       n*          * = a word ends at this node
```

- The **root** is the empty string.
- Each **edge** adds one character, so the path `t`, `e` spells `te`.
- `tea` and `ten` share the path `te`, which is stored once.
- `in` has a mark, but `te` has none, so `te` is not a stored word.

To search `ten`, follow `t`, `e`, `n` and check the mark. You never look at the other words.

| Operation, on n words | Trie | Hash set | Sorted array |
|---|---|---|---|
| Search a word of length L | O(L) | O(L) on average | O(L log n) |
| Any word with a prefix of length p? | O(p) | O(n p), check every word | O(p log n) |
| List words in order | one DFS | sort first | already sorted |

## 2. Children: array or map

A node must find "my child for letter c". There are two common choices.

| | `array`, 26 slots | `std::map` | `std::unordered_map` |
|---|---|---|---|
| Find a child, with s children | O(1) | O(log s) | O(1) on average |
| Memory per node | 26 slots, even for 1 child | real children, plus overhead | real children, plus overhead |
| Children in letter order | yes | yes | no |
| Choose it when | lowercase letters only | large alphabet, order needed | large alphabet, order not needed |

With 8-byte pointers, 100,000 nodes of 26 slots take about 21 MB. In an interview, use the array for lowercase letters and mention the map option.

Most solutions below keep all nodes in one `vector` and store child **indexes**, so there is nothing to `delete`. Index 0 is the root. No edge points to the root, so 0 also means "no child".

## 3. The complete trie class

This class stores words of letters `a` to `z`, possibly many copies. Each node keeps:

- `pass`: how many stored copies go through this node or end here.
- `ends`: how many stored copies end exactly here.

State after each operation. The number after a letter is its `pass`, and `*` means `ends > 0`.

```text
insert("car")      c1 - a1 - r1*

insert("cat")      c2 - a2 - r1*
                              \ t1*

insert("ca")       c3 - a3* - r1*
                               \ t1*

search("c") -> false, startsWith("c") -> true  (no change)
countWordsStartingWith("ca") -> 3
autocomplete("ca", 2) -> ca, car

erase("car")       c2 - a2* - t1*     (r reached 0 and was freed)

erase("ca")        c1 - a1 - t1*      (only the mark is gone)

erase("dog") -> false     no change

erase("cat")       empty: only the root is left
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Trie {
    struct Node {
        array<Node*, 26> next{};  // all nullptr at the start
        int pass = 0, ends = 0;
        Node() = default;
        Node(const Node&) = delete;  // a copy would free the same children twice
        ~Node() {
            for (Node* child : next) delete child;  // deleting nullptr is allowed
        }
    };
    Node root;  // its destructor frees the whole tree

    const Node* walk(const string& s) const {  // node that spells s, or nullptr
        const Node* node = &root;
        for (char c : s) {
            node = node->next[c - 'a'];
            if (!node) return nullptr;
        }
        return node;
    }
    static void collect(const Node* node, string& word, int k, vector<string>& out) {
        if ((int)out.size() == k) return;
        if (node->ends > 0) out.push_back(word);  // a word comes before its extensions
        for (int i = 0; i < 26; i++) {
            if (!node->next[i]) continue;
            word.push_back(char('a' + i));
            collect(node->next[i], word, k, out);
            word.pop_back();
        }
    }
    static int checkNode(const Node* node) {  // test helper
        int below = 0, sum = node->ends;
        for (const Node* child : node->next) {
            if (!child) continue;
            assert(child->pass > 0);  // no dead branches are left behind
            sum += child->pass;
            below += 1 + checkNode(child);
        }
        assert(sum == node->pass);
        return below;
    }

public:
    void insert(const string& word) {
        Node* node = &root;
        node->pass++;
        for (char c : word) {
            Node*& child = node->next[c - 'a'];  // a reference, so we can fill the slot
            if (!child) child = new Node();
            node = child;
            node->pass++;
        }
        node->ends++;
    }
    int countWordsEqualTo(const string& word) const {
        const Node* node = walk(word);
        return node ? node->ends : 0;
    }
    int countWordsStartingWith(const string& prefix) const {
        const Node* node = walk(prefix);
        return node ? node->pass : 0;
    }
    bool search(const string& word) const { return countWordsEqualTo(word) > 0; }
    bool startsWith(const string& prefix) const { return countWordsStartingWith(prefix) > 0; }

    bool erase(const string& word) {  // removes one copy
        if (!search(word)) return false;  // check first, or the counts become wrong
        Node* node = &root;
        node->pass--;
        for (char c : word) {
            Node*& child = node->next[c - 'a'];
            if (--child->pass == 0) {
                delete child;  // no other word needs this branch
                child = nullptr;
                return true;
            }
            node = child;
        }
        node->ends--;
        return true;
    }
    vector<string> autocomplete(const string& prefix, int k) const {  // first k distinct words
        vector<string> out;
        const Node* node = walk(prefix);
        string word = prefix;
        if (node) collect(node, word, k, out);
        return out;
    }
    int checkedNodeCount() const { return checkNode(&root); }
};

int main() {
    Trie trie;
    assert(!trie.startsWith(""));  // no word yet
    trie.insert("car");
    trie.insert("cat");
    trie.insert("ca");
    assert(trie.search("ca") && !trie.search("c") && trie.startsWith("c"));
    assert(trie.countWordsStartingWith("ca") == 3);
    assert((trie.autocomplete("ca", 2) == vector<string>{"ca", "car"}));
    assert(trie.erase("car") && !trie.startsWith("car"));
    assert(trie.erase("ca") && !trie.search("ca") && trie.search("cat"));
    assert(!trie.erase("dog") && !trie.erase("c"));
    assert(trie.erase("cat") && trie.checkedNodeCount() == 0);

    // random test against a map: word to copies
    mt19937 rng(7);
    Trie t;
    map<string, int> model;
    for (int step = 0; step < 3000; step++) {
        string w;
        for (int len = rng() % 5; len > 0; len--) w += char('a' + rng() % 3);
        if (rng() % 2) {
            t.insert(w);
            model[w]++;
        } else {
            bool had = model.count(w) > 0;
            assert(t.erase(w) == had);
            if (had && --model[w] == 0) model.erase(w);
        }
        int withPrefix = 0;
        vector<string> expected;  // map keys are sorted
        set<string> prefixes;
        for (const auto& [s, copies] : model) {
            if (s.compare(0, w.size(), w) == 0) {
                withPrefix += copies;
                if (expected.size() < 3) expected.push_back(s);
            }
            for (int len = 1; len <= (int)s.size(); len++) prefixes.insert(s.substr(0, len));
        }
        assert(t.countWordsStartingWith(w) == withPrefix && t.autocomplete(w, 3) == expected);
        assert(t.countWordsEqualTo(w) == (model.count(w) ? model[w] : 0));
        assert(t.checkedNodeCount() == (int)prefixes.size());  // one node per distinct prefix
    }
    cout << "All tests passed\n";
}
```

**Costs.** `insert`, `erase` and both counts take O(L) steps, and each new or freed node touches 26 slots. `autocomplete` visits at most all nodes below the prefix. The space is O(26 N) for N nodes, plus recursion as deep as the longest word.

## 4. Wildcard search and autocomplete

**Wildcard.** In the pattern `.o`, the dot matches any one letter. You try the children of the root in letter order: `i` has no child `o`, so go back and try `t`, which succeeds. [P5](#p5-design-add-and-search-words-data-structure-leetcode-211-medium) has the code.

**Autocomplete.** A DFS below the prefix node that checks a node's own mark first, then children `a` to `z`, lists words in dictionary order. You can also store the top 3 in each node ahead of time, as in [P6](#p6-search-suggestions-system-leetcode-1268-medium).

## 5. Compressed trie (radix tree)

Long words that share little create long chains of nodes with one child each. A **compressed trie**, also called a **radix tree**, merges each such chain into one edge that carries a string. Here are `team`, `test` and `toast`:

```text
plain trie (10 nodes + root)      radix tree (5 nodes + root)

t - e - a - m*                    "t"
|    \                              "e"
|     s - t*                          "am"*
|                                     "st"*
o - a - s - t*                      "oast"*
```

On the right, each line is an edge.

- A node (other than the root) stays only if a word ends there or it has two or more children.
- So W distinct non-empty words need at most 2W nodes including the root, however long they are.
- Insert may **split** an edge: adding `tea` splits `"am"` into `"a"` (marked) and `"m"`.

In interviews, explaining it is usually enough.

## 6. Bitwise trie for maximum XOR

**XOR** gives a 1 bit where two numbers differ. Store each number in a trie as a string of bits with a fixed width, **highest bit first**. With 3 bits, the numbers 2 (`010`), 3 (`011`) and 5 (`101`) look like this:

```text
          (root)
        0/      \1
        o        o
       1|        |0
        o        o
      0/ \1      |1
      2   3      5
```

To find the stored number with the largest XOR with `x = 5 = 101`, go down and **prefer the opposite bit**:

| Bit | Bit of x | Wanted | Does that child exist? | Go to | Result so far |
|---|---|---|---|---|---|
| 2 | 1 | 0 | yes | `0` | `1` |
| 1 | 0 | 1 | yes | `01` | `11` |
| 0 | 1 | 0 | yes | `010` | `111` |

The partner is 2, and `5 XOR 2 = 7`.

**Why greedy is safe:** a 1 at bit b is worth 2^b, and all lower bits together only 2^b - 1. So among the partners still possible, one that gives a 1 here beats every one that gives a 0.

State after each operation, listing the stored bit paths:

```text
insert(5)     101
insert(2)     010, 101
insert(3)     010, 011, 101     (3 shares the nodes 0, 1 with 2)
maxXor(5)     no change, answer 7
```

Each operation takes O(bits) time, and each insert adds at most that many nodes. To support **deletion**, keep a pass count in each node, as in section 3, and treat count 0 as missing. P7 below has the code.

**Count partners with XOR below k** (needs pass counts). Go from the high bit. If `k` has a 1 there, add the count of the child equal to the bit of `x` (all its XORs are smaller), then take the other child. If `k` has a 0, take the equal child. Stop at a missing child.

**Subarrays:** let `p[i]` be the XOR of the first i elements. A subarray XOR is `p[i] XOR p[j]`, so store every `p[i]`, including `p[0] = 0`.

## 7. Ternary search tree (short note)

A **ternary search tree** keeps one character in each node and has three children: **less**, **equal** and **greater**. Go left or right to find the right letter for the current position, and down the **equal** child to reach the next position. After inserting `cat`, `cup` and `ant`:

```text
c
|- less ---> a -(equal)-> n -(equal)-> t*          ant
|- equal --> a -(equal)-> t*                       cat
             |- greater -> u -(equal)-> p*         cup
```

It needs less memory than 26-slot nodes and keeps prefix search and letter order. A search costs about O(L + log n) for n words if the tree is balanced. Use it for large alphabets.

## 8. Shortest unique prefix for every word

For each of several distinct words, find the shortest prefix that no other word has. For `zebra, dog, duck, dove` the answer is `z, dog, du, dov`.

Insert all words with pass counts, as in section 3. Walk each word until a letter reaches a node with `pass == 1`: only this word goes there. This is O(S) steps for S total letters. A word that is a prefix of another word has no unique prefix, so return the whole word.

## 9. Solved problems

### P1. Implement Trie (Prefix Tree) ([LeetCode 208](https://leetcode.com/problems/implement-trie-prefix-tree/), Medium)

**Problem:** Build a class with `insert(word)`, `search(word)` and `startsWith(prefix)`. All strings are non-empty lowercase words.

**Example:** After `insert("apple")`, `search("app")` is false and `startsWith("app")` is true.

**Pattern:** Trie, Data structure implementation

**How to recognize it:** It asks about prefixes, with inserts and questions mixed.

**Brute force:** Compare every stored word on each call: O(n L).

**Key idea:** `search` and `startsWith` walk the same path. `search` also needs the end mark.

**Dry run:**

| Call | Walk | Mark at the last node? | Result |
|---|---|---|---|
| `insert("apple")` | creates a, p, p, l, e | set on `e` | |
| `search("app")` | all found | no | false |
| `startsWith("app")` | all found | not needed | true |
| `insert("app")` | no new node | set on the second `p` | |
| `search("app")` | all found | yes | true |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Trie {
    vector<array<int, 26>> child;
    vector<bool> isWord;

    int walk(const string& s) const {  // the node that spells s (s not empty), or 0
        int at = 0;
        for (char c : s) {
            at = child[at][c - 'a'];
            if (at == 0) break;  // without this, we would start again from the root
        }
        return at;
    }

public:
    Trie() : child(1), isWord(1, false) {}

    void insert(string word) {
        int at = 0;
        for (char c : word) {
            if (child[at][c - 'a'] == 0) {
                child[at][c - 'a'] = (int)child.size();
                child.push_back({});
                isWord.push_back(false);
            }
            at = child[at][c - 'a'];
        }
        isWord[at] = true;
    }
    bool search(string word) { return isWord[walk(word)]; }  // the root is never marked
    bool startsWith(string prefix) { return walk(prefix) != 0; }
};

int main() {
    Trie trie;
    assert(!trie.startsWith("a"));
    trie.insert("apple");
    assert(trie.search("apple") && !trie.search("app") && trie.startsWith("app"));
    trie.insert("app");
    assert(trie.search("app"));
    assert(!trie.startsWith("axp"));  // must stop at the missing x
    cout << "All tests passed\n";
}
```

**Complexity:** O(L) time for each call, one step per letter. O(26 S) space for S inserted letters.

### P2. Longest Word in Dictionary ([LeetCode 720](https://leetcode.com/problems/longest-word-in-dictionary/), Medium)

**Problem:** Find the longest word that can be built one letter at a time through words in the list. On a tie, take the first in dictionary order. If none, return `""`.

**Example:** `["a","banana","app","appl","ap","apply","apple"]` gives `"apple"`: `a, ap, app, appl, apple` are all listed. `apply` has the same length but comes later.

**Pattern:** Trie, Sorting

**How to recognize it:** "Built one character at a time" means **every prefix** of the answer is a word: every node on its path has a mark.

**Brute force:** Search the list for every prefix of every word: O(n^2 L^2).

**Key idea:** Sort the words, so that every prefix is inserted before its extensions. While you insert a word, check that each node **before its last one** is already marked. Keep a word only if it is strictly longer than the best, so a tie keeps the earlier one.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string longestWord(vector<string>& words) {
        vector<array<int, 26>> child(1);
        vector<bool> isWord(1, false);
        sort(words.begin(), words.end());
        string best;
        for (const string& w : words) {
            int at = 0;
            bool buildable = true;
            for (int i = 0; i < (int)w.size(); i++) {
                int d = w[i] - 'a';
                if (child[at][d] == 0) {
                    child[at][d] = (int)child.size();
                    child.push_back({});
                    isWord.push_back(false);
                }
                at = child[at][d];
                if (i + 1 < (int)w.size() && !isWord[at]) buildable = false;
            }
            isWord[at] = true;
            if (buildable && w.size() > best.size()) best = w;
        }
        return best;
    }
};

int main() {
    Solution s;
    vector<string> a{"a", "banana", "app", "appl", "ap", "apply", "apple"};
    assert(s.longestWord(a) == "apple");
    vector<string> b{"ab"};  // "a" is missing
    assert(s.longestWord(b) == "");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n * M) to sort n words of length up to M, then O(26 S) time and space for S total letters.

### P3. Replace Words ([LeetCode 648](https://leetcode.com/problems/replace-words/), Medium)

**Problem:** In a sentence, replace every word that starts with a root from a list by that root. Use the shortest root that fits.

**Example:** roots `["cat","bat","rat"]`, sentence `"the cattle was rattled by the battery"` gives `"the cat was rat by the bat"`.

**Pattern:** Trie, String manipulation

**How to recognize it:** "The shortest root that is a prefix", asked for many words.

**Brute force:** Compare every sentence word with every root: O(words * roots * root length).

**Key idea:** Walk the word down the trie of roots. The **first** end mark you meet is the shortest root. If the path breaks first, keep the word.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string replaceWords(vector<string>& dictionary, string sentence) {
        vector<array<int, 26>> child(1);
        vector<bool> isRoot(1, false);
        for (const string& root : dictionary) {
            int at = 0;
            for (char c : root) {
                if (child[at][c - 'a'] == 0) {
                    child[at][c - 'a'] = (int)child.size();
                    child.push_back({});
                    isRoot.push_back(false);
                }
                at = child[at][c - 'a'];
            }
            isRoot[at] = true;
        }
        stringstream in(sentence);
        string word, result;
        while (in >> word) {
            int at = 0;
            size_t keep = word.size();
            for (size_t i = 0; i < word.size(); i++) {
                at = child[at][word[i] - 'a'];
                if (at == 0) break;  // no root continues this way
                if (isRoot[at]) {
                    keep = i + 1;
                    break;
                }
            }
            if (!result.empty()) result += ' ';
            result.append(word, 0, keep);
        }
        return result;
    }
};

int main() {
    Solution s;
    vector<string> a{"cat", "bat", "rat"};
    assert(s.replaceWords(a, "the cattle was rattled by the battery") == "the cat was rat by the bat");
    vector<string> b{"aaa", "a"};  // the shortest root wins
    assert(s.replaceWords(b, "aaaa ba") == "a ba");
    assert(s.replaceWords(a, "ca") == "ca");  // shorter than every root
    cout << "All tests passed\n";
}
```

**Complexity:** O(26 R + T) time and space, for R letters in the roots and T characters in the sentence.

### P4. Map Sum Pairs ([LeetCode 677](https://leetcode.com/problems/map-sum-pairs/), Medium)

**Problem:** Support `insert(key, val)`, where a repeated key replaces its old value, and `sum(prefix)`, the total value of all keys with that prefix.

**Example:** insert `apple = 3`, `sum("ap")` is 3. Insert `app = 2`, `sum("ap")` is 5.

**Pattern:** Trie, Hash map lookup

**How to recognize it:** "Sum of values over all keys with this prefix", with updates between questions.

**Brute force:** Keep a map and check every key in `sum`: O(n L) for each question.

**Key idea:** Store in each node the total of all keys below it. When a key changes, add the **difference** `new - old` to every node on its path. Adding `new` alone would count a replaced key twice.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MapSum {
    vector<array<int, 26>> child;
    vector<int> total;  // long long if sums can pass 2 billion
    unordered_map<string, int> value;

public:
    MapSum() : child(1), total(1, 0) {}

    void insert(string key, int val) {
        int change = val - value[key];  // a new key starts at 0
        value[key] = val;
        int at = 0;
        for (char c : key) {
            if (child[at][c - 'a'] == 0) {
                child[at][c - 'a'] = (int)child.size();
                child.push_back({});
                total.push_back(0);
            }
            at = child[at][c - 'a'];
            total[at] += change;
        }
    }
    int sum(string prefix) {  // prefix is not empty
        int at = 0;
        for (char c : prefix) {
            at = child[at][c - 'a'];
            if (at == 0) return 0;
        }
        return total[at];
    }
};

int main() {
    MapSum m;
    assert(m.sum("a") == 0);
    m.insert("apple", 3);
    assert(m.sum("ap") == 3);
    m.insert("app", 2);
    assert(m.sum("ap") == 5);
    m.insert("apple", 1);  // replace 3 by 1
    assert(m.sum("ap") == 3 && m.sum("apple") == 1 && m.sum("b") == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** `insert` is O(26 L) on average, because of the hash map and new nodes. `sum` is O(L). O(26 S) space.

### P5. Design Add and Search Words Data Structure ([LeetCode 211](https://leetcode.com/problems/design-add-and-search-words-data-structure/), Medium)

**Problem:** Support `addWord(word)` and `search(pattern)`, where `.` in the pattern matches any one letter. The whole word must match. A pattern has at most 2 dots.

**Example:** after adding `bad`, `dad`, `mad`: `search("pad")` is false, `search(".ad")` and `search("b..")` are true.

**Pattern:** Trie, Tree DFS

**How to recognize it:** Whole-word search with single-letter wildcards. A hash set finds only complete keys, so you would guess every dot.

**Brute force:** Compare the pattern with every word: O(n L) per search.

**Key idea:** Follow one child for a letter, try every child for a dot, and require a mark at the end.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class WordDictionary {
    vector<array<int, 26>> child;
    vector<bool> isWord;

    bool match(const string& pattern, int i, int node) const {
        if (i == (int)pattern.size()) return isWord[node];
        if (pattern[i] != '.') {
            int next = child[node][pattern[i] - 'a'];
            return next != 0 && match(pattern, i + 1, next);
        }
        for (int next : child[node])
            if (next != 0 && match(pattern, i + 1, next)) return true;
        return false;
    }

public:
    WordDictionary() : child(1), isWord(1, false) {}

    void addWord(string word) {
        int at = 0;
        for (char c : word) {
            if (child[at][c - 'a'] == 0) {
                child[at][c - 'a'] = (int)child.size();
                child.push_back({});
                isWord.push_back(false);
            }
            at = child[at][c - 'a'];
        }
        isWord[at] = true;
    }
    bool search(string word) { return match(word, 0, 0); }
};

int main() {
    WordDictionary d;
    assert(!d.search("."));  // empty dictionary
    d.addWord("bad");
    d.addWord("dad");
    d.addWord("mad");
    assert(!d.search("pad") && d.search("bad") && d.search(".ad") && d.search("b.."));
    assert(!d.search("ba") && !d.search("b..."));  // too short, too long
    cout << "All tests passed\n";
}
```

**Complexity:** `addWord` is O(26 L). A search without dots is O(L). With d dots (here at most 2) it visits O(26^d L) nodes at most, never more than the whole trie, checking up to 26 slots at each. O(26 S) space for S added letters, plus O(L) stack.

### P6. Search Suggestions System ([LeetCode 1268](https://leetcode.com/problems/search-suggestions-system/), Medium)

**Problem:** After each typed letter of `searchWord`, return up to three products that start with the typed text, the smallest in dictionary order. Product names are distinct.

**Example:** products `["mobile","mouse","moneypot","monitor","mousepad"]`, word `"mouse"`. The last of the 5 lists is `["mouse","mousepad"]`.

**Pattern:** Trie, Sorting

**How to recognize it:** "Suggest after each character" is autocomplete: the prefix grows by one letter each time.

**Brute force:** For each prefix, check every product and sort the matches: a pass and a sort per letter.

**Key idea:** Sort the products first. Insert them in that order, and let every node remember the first three that pass through. Typing a letter is then one step down.

**Dry run:** sorted: `mobile, moneypot, monitor, mouse, mousepad`. After `m` and `mo`, the first three are `mobile, moneypot, monitor`. After `mou`, `mous` and `mouse`, only `mouse, mousepad` remain.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<string>> suggestedProducts(vector<string>& products, string searchWord) {
        sort(products.begin(), products.end());
        vector<array<int, 26>> child(1);
        vector<vector<int>> top(1);  // up to 3 product indexes for each node
        for (int i = 0; i < (int)products.size(); i++) {
            int at = 0;
            for (char c : products[i]) {
                if (child[at][c - 'a'] == 0) {
                    child[at][c - 'a'] = (int)child.size();
                    child.push_back({});
                    top.push_back({});
                }
                at = child[at][c - 'a'];
                if (top[at].size() < 3) top[at].push_back(i);
            }
        }
        vector<vector<string>> result;
        int at = 0;
        bool alive = true;
        for (char c : searchWord) {
            if (alive) {
                at = child[at][c - 'a'];
                alive = at != 0;  // once the path breaks, it stays broken
            }
            result.emplace_back();
            if (alive)
                for (int i : top[at]) result.back().push_back(products[i]);
        }
        return result;
    }
};

int main() {
    Solution s;
    vector<string> p{"mobile", "mouse", "moneypot", "monitor", "mousepad"};
    auto r = s.suggestedProducts(p, "mouse");
    assert((r[0] == vector<string>{"mobile", "moneypot", "monitor"} && r[1] == r[0]));
    assert((r[2] == vector<string>{"mouse", "mousepad"} && r[4] == r[2]));
    vector<string> q{"ab"};
    auto t = s.suggestedProducts(q, "xa");  // must not restart after the missing x
    assert(t[0].empty() && t[1].empty());
    cout << "All tests passed\n";
}
```

**Complexity:** Sorting is O(n log n * M) for names up to length M, and building is O(26 S). Each typed letter is one step plus copying at most three names. O(26 S) space, plus the output.

**Follow-up:** "Without a trie?" After sorting, `lower_bound(prefix)` finds the first candidate. Check that it and the next two start with the prefix.

### P7. Maximum XOR of Two Numbers in an Array ([LeetCode 421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/), Medium)

**Problem:** Return the largest `nums[i] XOR nums[j]`, where `i` may equal `j`. The numbers are non-negative 32-bit integers.

**Example:** `[3,10,5,25,2,8]` gives 28, from `5 XOR 25`.

**Pattern:** Trie, Bit manipulation

**How to recognize it:** "Maximum XOR of a pair". XOR depends on single bits, not on the order of values.

**Brute force:** Try every pair: O(n^2), about 2 * 10^10 pairs for 200,000 numbers.

**Key idea:** For each number, add it to a bitwise trie, then find its best partner greedily, as in section 6.

**Dry run:** the query for 25 = `11001`, when 3, 10, 5 and 25 are stored (5 bits shown). At bits 4 and 3 it can take the opposite bit, which leaves 3 and 5. At bit 2 only 5 = `00101` remains. At bits 1 and 0 the wanted child is missing. The result is `11100` = 28.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findMaximumXOR(vector<int>& nums) {
        vector<array<int, 2>> child{{0, 0}};  // node 0 is the root, and 0 also means "no child"
        int best = 0;
        for (int x : nums) {
            int at = 0;
            for (int b = 30; b >= 0; b--) {  // insert first, so the trie is never empty
                int d = (x >> b) & 1;
                if (child[at][d] == 0) {
                    child[at][d] = (int)child.size();
                    child.push_back({0, 0});
                }
                at = child[at][d];
            }
            int node = 0, value = 0;  // value = x XOR the best partner
            for (int b = 30; b >= 0; b--) {
                int d = (x >> b) & 1, next = child[node][1 - d];
                if (next != 0) value |= 1 << b;  // the opposite bit exists
                else next = child[node][d];
                node = next;
            }
            best = max(best, value);
        }
        return best;
    }
};

int main() {
    Solution s;
    vector<int> a{3, 10, 5, 25, 2, 8};
    assert(s.findMaximumXOR(a) == 28);
    vector<int> b{7};  // paired with itself
    assert(s.findMaximumXOR(b) == 0);
    vector<int> c{0, INT_MAX};  // all 31 bits differ
    assert(s.findMaximumXOR(c) == INT_MAX);
    cout << "All tests passed\n";
}
```

**Complexity:** O(31 n) time, because each number walks 31 levels twice. O(31 n) space for the nodes.

**Follow-up:** "Without a trie?" Fix the answer bit by bit from the top, using a hash set of number prefixes: O(31 n) on average.

### P8. Maximum XOR With an Element From Array ([LeetCode 1707](https://leetcode.com/problems/maximum-xor-with-an-element-from-array/), Hard)

**Problem:** For each query `[x, m]`, return the largest `x XOR num` over the numbers with `num <= m`, or -1 if there is none. All values are from 0 to 10^9.

**Example:** `nums = [0,1,2,3,4]`, queries `[[3,1],[1,3],[5,6]]` give `[3,3,7]`.

**Pattern:** Trie, Offline query processing, Bit manipulation

**How to recognize it:** Maximum XOR, but a **limit** allows only part of the array. All queries are known in advance, so you may reorder them.

**Brute force:** Scan the array for each query: O(n q), up to 10^10 steps.

**Key idea:** Sort the numbers, and take the queries by increasing `m` ([offline processing](../05-core-patterns/20-offline-query-processing.md)). Before a query, insert every number that is at most `m`. The trie then holds exactly the allowed numbers.

**Dry run:** for `[3,1]`, insert 0 and 1: the best is `3 XOR 0 = 3`. For `[1,3]`, add 2 and 3: the best is `1 XOR 2 = 3`. For `[5,6]`, add 4: the best is `5 XOR 2 = 7`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> maximizeXor(vector<int>& nums, vector<vector<int>>& queries) {
        sort(nums.begin(), nums.end());
        vector<int> order(queries.size());
        iota(order.begin(), order.end(), 0);
        sort(order.begin(), order.end(), [&](int a, int b) { return queries[a][1] < queries[b][1]; });
        vector<array<int, 2>> child{{0, 0}};
        vector<int> answer(queries.size(), -1);
        int added = 0;
        for (int q : order) {
            int x = queries[q][0], limit = queries[q][1];
            for (; added < (int)nums.size() && nums[added] <= limit; added++) {
                int at = 0;
                for (int b = 29; b >= 0; b--) {  // 10^9 is below 2^30
                    int d = (nums[added] >> b) & 1;
                    if (child[at][d] == 0) {
                        child[at][d] = (int)child.size();
                        child.push_back({0, 0});
                    }
                    at = child[at][d];
                }
            }
            if (added == 0) continue;  // nothing is allowed: keep -1
            int at = 0, best = 0;
            for (int b = 29; b >= 0; b--) {
                int d = (x >> b) & 1, next = child[at][1 - d];
                if (next != 0) best |= 1 << b;
                else next = child[at][d];
                at = next;
            }
            answer[q] = best;  // original position
        }
        return answer;
    }
};

int main() {
    Solution s;
    vector<int> a{0, 1, 2, 3, 4};
    vector<vector<int>> qa{{3, 1}, {1, 3}, {5, 6}};
    assert((s.maximizeXor(a, qa) == vector<int>{3, 3, 7}));
    vector<int> b{5, 2, 4, 6, 6, 3};
    vector<vector<int>> qb{{12, 4}, {8, 1}, {6, 3}};
    assert((s.maximizeXor(b, qb) == vector<int>{15, -1, 5}));
    vector<int> c{0};  // the answer 0 is different from "no number"
    vector<vector<int>> qc{{0, 0}};
    assert((s.maximizeXor(c, qc) == vector<int>{0}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n + q log q + 30 (n + q)) time: two sorts, then 30 levels for each insert and query. O(30 n + q) space.

**Follow-up:** "Queries arrive one at a time." Insert all numbers first, store in each node the **smallest** number below it, and enter only children whose smallest is at most `m`.

### P9. Word Search II ([LeetCode 212](https://leetcode.com/problems/word-search-ii/), Hard)

**Problem:** Given a grid of letters and a list of distinct words, return the words that can be spelled by a path of neighbor cells (up, down, left, right). A path uses each cell at most once.

**Example:**

```text
o a a n
e t a e      words = oath, pea, eat, rain
i h k r      found: oath, eat
i f l v
```

**Pattern:** Trie, Backtracking: constraint search

**How to recognize it:** A grid search for **many** words. The walk can stop when no word starts with the letters so far.

**Brute force:** [Search each word alone](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md): O(W m n 3^L) for W words of length L, too slow for 30,000 words.

**Key idea:** Put all words in a trie. Move on the grid and in the trie together. Backtrack: mark the cell, explore, then restore it. Two extra steps:

1. When you reach a word, record it, **erase its mark** so that it is reported once, and keep going, because a longer word may follow.
2. **Prune:** remove a node with no mark and no children, so later paths skip it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    struct Node {
        array<int, 26> child{};
        int children = 0, word = -1;  // index of the word that ends here
    };

public:
    vector<string> findWords(vector<vector<char>>& board, vector<string>& words) {
        vector<Node> nodes(1);
        for (int i = 0; i < (int)words.size(); i++) {
            int at = 0;
            for (char c : words[i]) {
                if (nodes[at].child[c - 'a'] == 0) {
                    nodes[at].child[c - 'a'] = (int)nodes.size();
                    nodes[at].children++;
                    nodes.emplace_back();
                }
                at = nodes[at].child[c - 'a'];
            }
            nodes[at].word = i;
        }
        int rows = board.size(), cols = board[0].size();
        vector<string> found;
        auto dfs = [&](auto&& self, int r, int c, int parent) -> void {
            if (r < 0 || r >= rows || c < 0 || c >= cols || board[r][c] == '#') return;
            char letter = board[r][c];
            int node = nodes[parent].child[letter - 'a'];
            if (node == 0) return;  // no remaining word goes this way
            if (nodes[node].word != -1) {
                found.push_back(words[nodes[node].word]);
                nodes[node].word = -1;
            }
            board[r][c] = '#';  // used by the current path
            self(self, r + 1, c, node);
            self(self, r - 1, c, node);
            self(self, r, c + 1, node);
            self(self, r, c - 1, node);
            board[r][c] = letter;
            if (nodes[node].children == 0 && nodes[node].word == -1) {
                nodes[parent].child[letter - 'a'] = 0;
                nodes[parent].children--;
            }
        };
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++) dfs(dfs, r, c, 0);
        return found;
    }
};

int main() {
    Solution s;
    vector<vector<char>> a;
    for (string row : {"oaan", "etae", "ihkr", "iflv"}) a.emplace_back(row.begin(), row.end());
    vector<string> w{"oath", "pea", "eat", "rain", "oa"};  // "oa" is a prefix of "oath"
    auto r = s.findWords(a, w);
    sort(r.begin(), r.end());
    assert((r == vector<string>{"eat", "oa", "oath"}));
    vector<vector<char>> b{{'a'}};
    vector<string> x{"aa", "a"};  // a cell cannot be used twice
    assert((s.findWords(b, x) == vector<string>{"a"}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(26 S) to build for S letters. The search is O(m n * 4 * 3^(L-1)) at worst: 4 first moves, then at most 3. O(26 S + L) space.

### P10. Prefix and Suffix Search ([LeetCode 745](https://leetcode.com/problems/prefix-and-suffix-search/), Hard)

**Problem:** `f(pref, suff)` returns the largest index of a word that starts with `pref` and ends with `suff`, or -1. Words have at most 7 letters.

**Example:** words `["apple"]`: `f("a", "e")` is 0.

**Pattern:** Trie, Design: data structure

**How to recognize it:** Conditions on both the start and the end, many questions, and **very short words**, which allow heavy preprocessing.

**Brute force:** Scan all words from the back for each question: O(n L) per question.

**Key idea:** Turn two conditions into one prefix. For `apple`, insert every `suffix{word`: `apple{apple`, `pple{apple`, and so on to `e{apple`. Then `f(pref, suff)` is a walk along `suff{pref`. The character `{` follows `z` in ASCII, so it is child 26. No word contains it, so `suff` must be a whole suffix. Insert indexes in increasing order, so each node keeps the largest.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class WordFilter {
    vector<array<int, 27>> child;
    vector<int> latest;  // largest word index that passes through

public:
    WordFilter(vector<string>& words) : child(1), latest(1, -1) {
        for (int i = 0; i < (int)words.size(); i++) {
            for (int start = 0; start < (int)words[i].size(); start++) {
                int at = 0;
                for (char c : words[i].substr(start) + "{" + words[i]) {
                    if (child[at][c - 'a'] == 0) {
                        child[at][c - 'a'] = (int)child.size();
                        child.push_back({});
                        latest.push_back(-1);
                    }
                    at = child[at][c - 'a'];
                    latest[at] = i;
                }
            }
        }
    }
    int f(string pref, string suff) {  // both are not empty
        int at = 0;
        for (char c : suff + "{" + pref) {
            at = child[at][c - 'a'];
            if (at == 0) return -1;
        }
        return latest[at];
    }
};

int main() {
    vector<string> one{"apple"};
    assert(WordFilter(one).f("a", "e") == 0);
    vector<string> words{"pop", "pup", "pop"};
    WordFilter filter(words);
    assert(filter.f("p", "p") == 2 && filter.f("pu", "p") == 1);
    assert(filter.f("po", "op") == 2);  // prefix and suffix overlap
    assert(filter.f("o", "p") == -1);
    cout << "All tests passed\n";
}
```

**Complexity:** A word of length L adds L keys of at most 2L + 1 characters, so building takes O(27 n L^2) time and space. Each question is O(L).

### P11. Concatenated Words ([LeetCode 472](https://leetcode.com/problems/concatenated-words/), Hard)

**Problem:** From a list of distinct non-empty words, return those made entirely of two or more words from the list. A word may be reused.

**Example:** in `["cat","cats","dog","catsdogcats"]`, the answer is `["catsdogcats"]`.

**Pattern:** Trie, 1D DP

**How to recognize it:** "Can this string be split into dictionary words?" is a DP over positions. One trie walk finds all words that start at a position.

**Brute force:** Try all ways to cut a word of length L: 2^(L-1) ways.

**Key idea:** `reach[i]` means the first i letters can be split into words. From each reachable start, walk the trie and mark every position where a word ends. Do not allow the single piece that is the whole word.

**Dry run:** `catsdogcats` (11 letters) with the example list.

| Reachable start | Words found from there | Marks |
|---|---|---|
| 0 | cat, cats | 3, 4 |
| 3 | none, no word starts with `s` | |
| 4 | dog | 7 |
| 7 | cat, cats | 10, 11 |

`reach[11]` is true.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> findAllConcatenatedWordsInADict(vector<string>& words) {
        vector<array<int, 26>> child(1);
        vector<bool> isWord(1, false);
        for (const string& w : words) {
            int at = 0;
            for (char c : w) {
                if (child[at][c - 'a'] == 0) {
                    child[at][c - 'a'] = (int)child.size();
                    child.push_back({});
                    isWord.push_back(false);
                }
                at = child[at][c - 'a'];
            }
            isWord[at] = true;
        }
        vector<string> result;
        for (const string& w : words) {
            int n = w.size();
            vector<bool> reach(n + 1, false);
            reach[0] = true;
            for (int start = 0; start < n; start++) {
                if (!reach[start]) continue;
                int at = 0;
                for (int end = start; end < n; end++) {
                    at = child[at][w[end] - 'a'];
                    if (at == 0) break;
                    bool wholeWord = start == 0 && end == n - 1;
                    if (isWord[at] && !wholeWord) reach[end + 1] = true;
                }
            }
            if (reach[n]) result.push_back(w);
        }
        return result;
    }
};

int main() {
    Solution s;
    vector<string> a{"cat", "cats", "dog", "catsdogcats"};
    assert((s.findAllConcatenatedWordsInADict(a) == vector<string>{"catsdogcats"}));
    vector<string> b{"a", "aa", "aaa"};  // pieces may repeat
    assert((s.findAllConcatenatedWordsInADict(b) == vector<string>{"aa", "aaa"}));
    vector<string> c{"abc"};  // a word alone is not a concatenation
    assert(s.findAllConcatenatedWordsInADict(c).empty());
    cout << "All tests passed\n";
}
```

**Complexity:** O(L^2) for each word of length L, because each start walks at most L letters, plus O(26 S) to build. O(26 S + L) space.

### P12. Palindrome Pairs ([LeetCode 336](https://leetcode.com/problems/palindrome-pairs/), Hard)

**Problem:** Given distinct words, return all index pairs `(i, j)`, `i != j`, where `words[i] + words[j]` is a palindrome (reads the same both ways). A word may be empty.

**Example:** `["abcd","dcba","lls","s","sssll"]` gives `(0,1), (1,0), (3,2), (2,4)`. For `(3,2)`: `"s" + "lls" = "slls"`.

**Pattern:** Trie, String manipulation

**How to recognize it:** Pairs of words where the end of one must **mirror** the start of the other. Reverse one side, and mirroring becomes prefix matching.

**Brute force:** Join and test every pair: O(n^2 L), about 10^10 steps for 5,000 words of 300 letters.

**Key idea:** Let `a = words[i]` and `r` = reverse of `words[j]`. `a + words[j]` is a palindrome exactly when one of these holds:

- `r` is shorter than `a`, `a` starts with `r`, and **the rest of `a`** is a palindrome.
- `r` is at least as long as `a`, `r` starts with `a`, and **the rest of `r`** is a palindrome.

Why (first case): the string ends with `words[j]`, so a palindrome must begin with `r`. With `a = r + t`, the string is `r + t + words[j]`. Its ends mirror each other, so it is a palindrome exactly when `t` is. The second case is similar.

So insert every reversed word. In each node, list the words whose remaining reversed part is a palindrome (second case). Then walk each `a`, and check for the first case at every word end on the way.

**Dry run:** the reversed words are `dcba, abcd, sll, s, llsss`. Walking `abcd` ends at reversed word 1: (0,1), and `dcba` gives (1,0). Walking `lls` ends inside `llsss` (word 4), rest `ss`: (2,4). Walking `s` ends inside `sll` (word 2), rest `ll`: (3,2). Walking `sssll` passes `s` (word 3), but `ssll` is not a palindrome.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    struct Node {
        array<int, 26> child{};
        int word = -1;         // reversed word that ends here
        vector<int> restPal;   // words whose part from here on is a palindrome
    };
    static bool isPalindrome(const string& s, int from) {  // s from index "from" to the end
        for (int i = from, j = (int)s.size() - 1; i < j; i++, j--)
            if (s[i] != s[j]) return false;
        return true;
    }

public:
    vector<vector<int>> palindromePairs(vector<string>& words) {
        vector<Node> nodes(1);
        for (int i = 0; i < (int)words.size(); i++) {
            string r(words[i].rbegin(), words[i].rend());
            int at = 0;
            for (int d = 0; d < (int)r.size(); d++) {
                if (isPalindrome(r, d)) nodes[at].restPal.push_back(i);
                if (nodes[at].child[r[d] - 'a'] == 0) {
                    nodes[at].child[r[d] - 'a'] = (int)nodes.size();
                    nodes.emplace_back();
                }
                at = nodes[at].child[r[d] - 'a'];
            }
            nodes[at].word = i;
            nodes[at].restPal.push_back(i);  // the empty rest is a palindrome
        }
        vector<vector<int>> result;
        for (int i = 0; i < (int)words.size(); i++) {
            const string& a = words[i];
            int at = 0;
            bool alive = true;
            for (int d = 0; d < (int)a.size() && alive; d++) {
                int j = nodes[at].word;  // a shorter word: first case
                if (j != -1 && isPalindrome(a, d)) result.push_back({i, j});
                at = nodes[at].child[a[d] - 'a'];
                alive = at != 0;
            }
            if (!alive) continue;
            for (int j : nodes[at].restPal)  // equal or longer words: second case
                if (j != i) result.push_back({i, j});
        }
        return result;
    }
};

int main() {
    Solution s;
    auto run = [&](vector<string> words) {
        auto r = s.palindromePairs(words);
        sort(r.begin(), r.end());
        return r;
    };
    assert((run({"abcd", "dcba", "lls", "s", "sssll"}) == vector<vector<int>>{{0, 1}, {1, 0}, {2, 4}, {3, 2}}));
    assert((run({"a", ""}) == vector<vector<int>>{{0, 1}, {1, 0}}));  // empty word
    assert(run({"aa"}).empty());  // never pair a word with itself
    cout << "All tests passed\n";
}
```

**Complexity:** O(n L^2 + P) time for P returned pairs: each position of each word may need an O(L) check. O(26 S + n) space.

**Follow-up:** LeetCode asks for O(S) time. [Manacher's algorithm](../10-string-algorithms/01-palindromes-and-manacher.md) prepares each word in O(L), then answers each palindrome check in O(1).

### P13. K-th Smallest in Lexicographical Order ([LeetCode 440](https://leetcode.com/problems/k-th-smallest-in-lexicographical-order/), Hard)

**Problem:** Write the numbers 1 to n in dictionary order, as if they were strings. Return the k-th one. Here `1 <= k <= n <= 10^9`.

**Example:** `n = 13`: the order is `1, 10, 11, 12, 13, 2, 3, ...`, so `k = 2` gives 10.

**Pattern:** Trie, K-th by counting

**How to recognize it:** "k-th in lexicographical order" with huge n. The numbers form a trie of digits that you never need to build.

**Brute force:** Turn all numbers into strings and sort them: O(n log n) comparisons, too slow for 10^9.

**Key idea:** Dictionary order is the preorder (node first, then children from left to right) of this tree:

```text
            (root)
      1       2    3  ...  9        (n = 13)
  10 11 12 13
```

Count the current subtree. If it all comes before the answer, skip to the next sibling. Otherwise step into it. The subtree of prefix p covers `[p, p+1)`, then `[10p, 10p+10)`, and so on, cut off at n.

**Dry run:** `n = 13`, `k = 7`. We start on 1, so 6 steps remain.

| Current | Subtree size | Steps left | Action | Steps left after |
|---|---|---|---|---|
| 1 | 5 (1, 10 to 13) | 6 | skip to 2 | 1 |
| 2 | 1 | 1 | skip to 3 | 0 |

The answer is 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static long long subtreeSize(long long prefix, long long n) {  // numbers up to n with this start
        long long size = 0;
        for (long long first = prefix, past = prefix + 1; first <= n; first *= 10, past *= 10)
            size += min(past, n + 1) - first;
        return size;
    }

public:
    int findKthNumber(int n, int k) {
        long long current = 1, left = k - 1;
        while (left > 0) {
            long long size = subtreeSize(current, n);
            if (size <= left) {  // the answer is after this whole subtree
                left -= size;
                current++;
            } else {             // the answer is inside: step to the first child
                left--;
                current *= 10;
            }
        }
        return (int)current;
    }
};

int main() {
    Solution s;
    assert(s.findKthNumber(13, 2) == 10);
    assert(s.findKthNumber(13, 7) == 3 && s.findKthNumber(1, 1) == 1);
    assert(s.findKthNumber(1000000000, 1000000000) == 999999999);  // the last string in order
    assert(s.findKthNumber(100, 3) == 100 && s.findKthNumber(100, 4) == 11);  // 1, 10, 100, 11
    cout << "All tests passed\n";
}
```

**Complexity:** O(log^2 n) time: at most 10 levels with at most 9 skips each, and each count takes O(log n). O(1) space.

## Common pitfalls

1. **Treating a prefix as a word.** After `insert("apple")`, the path `app` exists. `search` must also check the end mark.
2. **Characters outside `a` to `z`.** `c - 'a'` is then outside the array. Change the child count, or use a map.
3. **Deleting a shared path.** Removing every node of `car` also destroys `cat`. Free a node only when its pass count is 0.
4. **A reference into a growing vector.** `int& slot = child[at][d];` followed by `child.push_back(...)` can leave `slot` dangling, because the vector may move its memory. Index again after the push.
5. **Continuing after a missing child** in the vector style. Index 0 is the root, so the walk silently starts again. Stop when the child is 0.
6. **Bitwise trie from the low bit, or with mixed widths.** The greedy choice needs the highest bit first and the same width for every value.

## Practice list

- [ ] [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) (LeetCode 14, Easy): walk while there is one child and no word end.
- [ ] [Implement Magic Dictionary](https://leetcode.com/problems/implement-magic-dictionary/) (LeetCode 676, Medium): change exactly one letter.
- [ ] [Extra Characters in a String](https://leetcode.com/problems/extra-characters-in-a-string/) (LeetCode 2707, Medium): DP with a trie walk.
- [ ] [Sum of Prefix Scores of Strings](https://leetcode.com/problems/sum-of-prefix-scores-of-strings/) (LeetCode 2416, Hard): add pass counts along each word.
- [ ] [Stream of Characters](https://leetcode.com/problems/stream-of-characters/) (LeetCode 1032, Hard): reversed words, walked from the newest letter.
- [ ] [Count Pairs With XOR in a Range](https://leetcode.com/problems/count-pairs-with-xor-in-a-range/) (LeetCode 1803, Hard): a bitwise trie with counts.

## Interview questions

<details>
<summary><strong>Q1. When would you choose a trie over a hash set?</strong></summary>

When I need prefixes, dictionary order, wildcards, or an early stop while building a string. For exact lookups only, a hash set is simpler.

</details>

<details>
<summary><strong>Q2. How much memory does a trie use, and how can you reduce it?</strong></summary>

At most one node for each inserted letter, plus the root. With array children each node has 26 slots. I can use map children, a radix tree, or a ternary search tree.

</details>

<details>
<summary><strong>Q3. How do you delete a word?</strong></summary>

I check that it is stored, then lower the counts along its path. A pass count of 0 means no word needs that node, so I free the branch. This takes O(L) steps.

</details>

<details>
<summary><strong>Q4. Why is the greedy choice correct for maximum XOR?</strong></summary>

A 1 at bit b is worth 2^b, more than all lower bits together. So if some stored number gives a 1 there, the best answer is among those numbers.

</details>
