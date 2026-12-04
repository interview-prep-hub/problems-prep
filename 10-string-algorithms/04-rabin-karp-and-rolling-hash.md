# Rabin-Karp and Rolling Hash

> **Level:** Intermediate · **Priority:** T1 · **Time:** 180 min · **Read first:** [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md), [Sliding window: fixed size](../05-core-patterns/04-sliding-window-fixed.md) · **Next:** [Aho-Corasick](05-aho-corasick.md)

A rolling hash turns a piece of a string into one number, and updates that number in O(1) when the piece moves. It lets you compare, store and look up substrings almost as cheaply as integers.

## Quick revision

- A **substring** is a contiguous part of a string. Contiguous means with no gaps.
- A **hash** here is a number computed from a string. Equal strings always give equal hashes. Different strings **usually** give different hashes.
- A **collision** is two different strings with the same hash.
- **Polynomial hash:** read the string as a number in base `B`, modulo `p`: `h = (h * B + value) % p` for each character.
- Give characters values from 1 upwards, never 0. Otherwise `"a"` and `"aa"` get the same hash.
- **Rolling update** for a window of length `m`: `h = ((h - out * B^(m-1)) * B + in) mod p`.
- In C++, `%` can return a negative number. Add `p` after a subtraction.
- **Prefix hashes:** `hash(start, len) = (h[start+len] - h[start] * B^len) mod p`. Any substring in O(1).
- **Rabin-Karp:** compare the window hash with the pattern hash. On equality, check the characters. Expected O(n + m), plus O(m) for each real match you check.
- Use the prime `p = 2^61 - 1` and a **random** base. Multiply with `__int128`.
- **Birthday bound:** with `k` different strings hashed modulo `p`, a collision has a good chance once `k` is near `sqrt(p)`. For `p` near 10^9 that is only tens of thousands.
- **Double hashing:** keep two hashes with two moduli. Two strings must collide in both.
- **Binary search plus hash:** if "a repeated piece of length L exists" also means one of length L-1 exists, binary search on L.

## How to recognize it

Ask these four questions. If all four answers are yes, think of a rolling hash.

1. Do you need to know whether pieces of a string or array are **exactly equal**, in the same order?
2. Are the pieces **contiguous**?
3. Are there **many** pieces: many comparisons, or many pieces to put into a set or a map?
4. Is it too slow to read or copy every piece character by character?

Then ask one more: is a very small chance of error acceptable, or can you check the characters after a hash match? In interviews the answer is almost always yes, but say it out loud.

| Words in the problem | What they tell you |
|---|---|
| "find all substrings of length k that appear more than once" | Fixed window, rolling hash, count the hashes |
| "longest duplicate substring", "longest repeated" | Binary search on the length, hash all windows |
| "longest common substring", "common to all paths" | Binary search on the length, intersect sets of hashes |
| "number of **distinct** substrings that ..." | Put hashes in a set, so equal pieces count once |
| "can be written as a + a", "two equal halves" | Compare two substring hashes in O(1) with prefix hashes |
| "find any of these patterns", all of the same length | Rabin-Karp with a map of pattern hashes |
| "compare two substrings" for many queries | Prefix hashes |
| "which suffix or substring is lexicographically smaller" (dictionary order) | Binary search the common prefix with hashes, then compare one character |
| "subarray" of integers that must equal another subarray | The same method: each integer is one "character" |
| "is this substring a palindrome" for many queries | Hash the string and its reverse, then compare the two |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "anagram", "permutation of p", letters in any order | [Fixed sliding window](../05-core-patterns/04-sliding-window-fixed.md) with letter counts | A rolling hash depends on order. Anagrams must ignore it. |
| One pattern in one text, with a guaranteed O(n + m) and no chance of error | [KMP](02-kmp.md) or the [Z-algorithm](03-z-algorithm.md) | They are exact, and their worst case is linear. |
| Many patterns of many different lengths | [Aho-Corasick](05-aho-corasick.md) | Rabin-Karp needs one pass over the text for every different length. |
| "words that start with this prefix" | [Trie](../07-trees/13-trie.md) | You walk a set of words letter by letter. |
| Characters may be skipped (a **subsequence**) | [LCS and edit distance](../09-dynamic-programming/07-lcs-and-edit-distance.md) | A hash describes only a contiguous piece. |
| "at most k edits", "similar strings" | [Edit distance](../09-dynamic-programming/07-lcs-and-edit-distance.md) | Changing one character gives a completely different hash. Hashes do not measure how close strings are. |
| "longest palindromic substring" only | [Palindromes and Manacher](01-palindromes-and-manacher.md) | Expanding from the center, or Manacher, is simpler and exact. |
| The k-th smallest substring, or many questions about all substrings of one long string | [Suffix arrays](06-suffix-arrays-and-lcp.md) or [suffix automaton](07-suffix-automaton-and-suffix-tree.md) | You need the substrings in order or in a structure. A set of hashes has neither. |
| A few short keys, such as grouping words | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | `unordered_map<string, ...>` is already fast enough. |

## 1. The idea in plain English

A library wants to find duplicate books. Comparing every pair page by page takes forever. So each book gets a short code computed from its text. Different codes prove that two books differ. Equal codes mean "probably the same, look closer".

A hash is that code. The special trick of a **rolling** hash is this: when your window of text slides by one character, you do not compute the code again from the start. You remove the old character and add the new one, in O(1).

Take the digit string `"31526"` and look for `"26"`. If you read each window of length 2 as a number, you get 31, 15, 52 and 26. Comparing two numbers is one step, and the next number comes from the previous one:

```text
31  ->  remove the 3 (31 - 30 = 1), shift (10), add 5  ->  15
15  ->  remove the 1 (15 - 10 = 5), shift (50), add 2  ->  52
52  ->  remove the 5 (52 - 50 = 2), shift (20), add 6  ->  26   found
```

## 2. A string as a number

The number 314 means `3*100 + 1*10 + 4`. Each place is worth 10 times the place to its right. 10 is the **base**.

A string works the same way. Give each letter a value (`a = 1`, `b = 2`, ..., `z = 26`) and pick a base `B`. With `B = 31`, the string `"cab"` is:

```text
3*31^2 + 1*31 + 2 = 2883 + 31 + 2 = 2916
```

You compute it from left to right, without powers. This is **Horner's method**: multiply what you have by `B`, then add the next value.

| Read | Calculation | h |
|---|---|---|
| start | | 0 |
| c (3) | 0 * 31 + 3 | 3 |
| a (1) | 3 * 31 + 1 | 94 |
| b (2) | 94 * 31 + 2 | 2916 |

Three choices matter here.

- **Order must count.** A plain sum of values gives `"ab"` and `"ba"` the same result. Powers of the base give each position its own weight.
- **No letter may be 0.** With `a = 0`, the strings `"a"`, `"aa"` and `"aaa"` are all 0, just as `7` and `007` are the same number.
- **The base must be larger than every value.** With `B = 10`, `"al"` (values 1, 12) gives 22, and so does `"bb"` (values 2, 2).

The number grows very fast, so you keep only the remainder modulo a number `p`: `h = (h * B + value) % p`. You may take the remainder after every step, because remainders work well with `+`, `-` and `*` (see [modular arithmetic](../11-math-geometry-games/03-modular-arithmetic.md)). The price is that different strings can now share a remainder. That is a collision.

## 3. The rolling update and Rabin-Karp

### The formula

For a window of length `m`, the leftmost character has the weight `B^(m-1)`. To slide the window by one:

```text
h = h - out * B^(m-1)     remove the leftmost character
h = h * B                 every remaining character moves one place up
h = h + in                add the new character on the right
(all modulo p)
```

**Rabin-Karp** uses this hash to find every position where a short string (the **pattern**) appears in a long string (the **text**). Compute the hash of the pattern once. Slide a window of the same length over the text. When the hashes differ, the window cannot match. When they are equal, compare the characters to be sure.

### Dry run with a tiny modulus

Text `"31526"`, pattern `"26"`, base 10, modulus 13. The pattern hash is `26 % 13 = 0`. The weight of the leftmost character is `10^1 % 13 = 10`.

| Start | Window | Rolling calculation | Hash | Equals 0? | Characters equal? |
|---|---|---|---|---|---|
| 0 | `31` | 31 mod 13 | 5 | no | not checked |
| 1 | `15` | 5 - 3*10 = -25, mod 13 is 1. Then 1*10 + 5 = 15 | 2 | no | not checked |
| 2 | `52` | 2 - 1*10 = -8, mod 13 is 5. Then 5*10 + 2 = 52 | 0 | yes | **no**: a collision |
| 3 | `26` | 0 - 5*10 = -50, mod 13 is 2. Then 2*10 + 6 = 26 | 0 | yes | yes: a match |

Window `52` is a **false hit**. This is why the character check exists. A tiny modulus like 13 makes false hits common. A large one makes them very rare.

Be careful with `-25`. In mathematics, `-25 mod 13` is 1. In C++, `-25 % 13` is `-12`. Add `p` to move the result back into `0 .. p-1`.

### Code

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// All start positions of pattern in text. An empty pattern gives no positions.
vector<int> rabinKarp(const string& text, const string& pattern) {
    const long long MOD = 1000000007, BASE = 131131;  // fixed for clarity, see section 4
    int n = text.size(), m = pattern.size();
    vector<int> positions;
    if (m == 0 || m > n) return positions;

    long long high = 1;  // BASE^(m-1): the weight of the leftmost character
    for (int i = 1; i < m; i++) high = high * BASE % MOD;

    long long target = 0, window = 0;
    for (int i = 0; i < m; i++) {
        target = (target * BASE + (unsigned char)pattern[i]) % MOD;
        window = (window * BASE + (unsigned char)text[i]) % MOD;
    }
    for (int start = 0; start + m <= n; start++) {
        // Equal hashes are only a hint. compare() proves the match.
        if (window == target && text.compare(start, m, pattern) == 0) positions.push_back(start);
        if (start + m == n) break;  // there is no next character to add
        window = (window - (unsigned char)text[start] * high % MOD + MOD) % MOD;
        window = (window * BASE + (unsigned char)text[start + m]) % MOD;
    }
    return positions;
}

int main() {
    assert((rabinKarp("31526", "26") == vector<int>{3}));
    assert((rabinKarp("aaaa", "aa") == vector<int>{0, 1, 2}));  // matches may overlap
    assert(rabinKarp("abc", "abcd").empty());                   // pattern longer than text
    assert(rabinKarp("abc", "").empty());
    assert((rabinKarp("abc", "abc") == vector<int>{0}));

    mt19937 rng(7);
    for (int round = 0; round < 2000; round++) {
        string text(rng() % 20, 'a'), pattern(1 + rng() % 4, 'a');
        for (char& c : text) c += rng() % 2;
        for (char& c : pattern) c += rng() % 2;
        vector<int> expected;
        for (size_t at = text.find(pattern); at != string::npos; at = text.find(pattern, at + 1))
            expected.push_back(at);
        assert(rabinKarp(text, pattern) == expected);
    }
    cout << "All tests passed\n";
}
```

**Cost.** Hashing the pattern and the first window takes O(m). Each slide takes O(1). Each hash match costs O(m) to check. With a good hash, false hits are rare, so the expected time is O(n + m + m * matches). The worst case is O(n * m), for example a long run of `a` searched for a run half as long, where every window is a real match. Extra space is O(1), apart from the output.

If you skip the check, the time is always O(n + m), but the answer can be wrong with a small probability.

## 4. Choosing the base and the modulus

| Modulus | Multiplying two values | How safe |
|---|---|---|
| `1000000007` or `998244353` (primes near 10^9) | Fits in `long long` | Weak alone when you compare many strings |
| `2^61 - 1` (a prime near 2.3 * 10^18) | The product needs `__int128`, a 128-bit integer type in GCC and Clang | Very safe with a random base. Use this by default |
| `2^64` (let `uint64_t` overflow) | No `%` at all, so it is the shortest code | Can be broken on purpose, for **every** base |

Rules:

1. **Use a prime modulus.** The proof below needs it.
2. **Values start at 1** and stay below the base. For any byte, use `(unsigned char)c + 1`, which is 1 to 256.
3. **Pick the base at random when the program starts**, between 257 and `p - 2`. If the base is fixed and known, someone can prepare two strings that collide, and hide them in a test case.

**Why a random base works.** Take two different strings of length `m`. The difference of their hashes is a polynomial in `B` of degree at most `m - 1`, and it is not all zeros. Modulo a prime, such a polynomial is zero for at most `m - 1` values of `B`. So if you pick `B` at random from about `p` values, these two strings collide with probability at most about `(m - 1) / p`. For `m = 100,000` and `p = 2^61 - 1`, that is below 10^-13.

**Why `2^64` fails.** Build a string of `a` and `b` like this: start with `"a"`, then again and again append a copy with `a` and `b` swapped: `a`, `ab`, `abba`, `abbabaab`, and so on. This is the **Thue-Morse string**. At length 2048, the string and its swapped copy have equal hashes modulo `2^64` for every odd base. The reason: their difference equals, up to the sign, `(B - 1)(B^2 - 1)(B^4 - 1)...` with 11 factors. For odd `B` every factor is even, and later factors contain higher powers of 2, so the product is divisible by `2^64`. An even base is worse, because `B^64` is already 0 modulo `2^64`, so early characters vanish from the hash. The program in section 5 shows the odd case.

## 5. Collisions, the birthday bound and double hashing

### How often do collisions happen?

Treat a good hash as a random number from `0` to `p - 1`. Then **one comparison** of two different strings is wrong with probability about `1/p`. With `p` near 10^9, one comparison is very safe.

But a set of hashes compares **every pair**. With `k` different strings there are `k * (k - 1) / 2` pairs, and each pair is a chance to collide. This is the **birthday paradox**: in a room of only 23 people, two probably share a birthday, because 23 people make 253 pairs.

The chance of at least one collision is about `1 - e^(-pairs / p)`. It reaches one half near `k = 1.18 * sqrt(p)`.

| Different strings k | Pairs (about) | Chance of a collision, p near 10^9 | p = 2^61 - 1 |
|---|---|---|---|
| 1,000 | 5 * 10^5 | 0.05% | about 2 * 10^-13 |
| 37,000 | 6.8 * 10^8 | about 50% | about 3 * 10^-10 |
| 100,000 | 5 * 10^9 | above 99% | about 2 * 10^-9 |
| 1,000,000 | 5 * 10^11 | practically certain | about 2 * 10^-7 |

Interview problems often put 10^5 hashes into one set. So **one modulus near 10^9 is not enough** there.

### Double hashing

Compute two hashes with two different moduli and bases. Treat them as one pair. Two strings must now collide in both at once, so the effective `p` is about the product, near 10^18. Since each part is below `2^32`, you can pack the pair into one 64-bit key.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long hashMod(const string& s, long long base, long long mod) {
    long long h = 0;
    for (unsigned char c : s) h = (h * base + c) % mod;
    return h;
}

uint64_t doubleHash(const string& s, long long base1, long long base2) {
    uint64_t first = hashMod(s, base1, 1000000007);
    uint64_t second = hashMod(s, base2, 998244353);
    return (first << 32) | second;  // both are below 2^32, so nothing is lost
}

// The "modulus 2^64" hash: unsigned overflow keeps the low 64 bits.
uint64_t overflowHash(const string& s, uint64_t base) {
    uint64_t h = 0;
    for (unsigned char c : s) h = h * base + c;
    return h;
}

int main() {
    mt19937_64 rng(2024);
    // 1) Birthday collision: 200,000 random strings give about 20 expected collisions.
    long long base1 = 1000 + rng() % 900000000, base2 = 1000 + rng() % 900000000;
    unordered_map<long long, string> seen;
    string first, second;
    for (int i = 0; i < 200000 && first.empty(); i++) {
        string s(10, 'a');
        for (char& c : s) c += rng() % 26;
        auto result = seen.emplace(hashMod(s, base1, 1000000007), s);
        if (!result.second && result.first->second != s) first = result.first->second, second = s;
    }
    assert(!first.empty() && first != second);
    assert(hashMod(first, base1, 1000000007) == hashMod(second, base1, 1000000007));
    assert(doubleHash(first, base1, base2) != doubleHash(second, base1, base2));

    // 2) Thue-Morse strings collide modulo 2^64.
    string a = "a";
    while (a.size() < 2048) {
        string swapped = a;
        for (char& c : swapped) c = (c == 'a') ? 'b' : 'a';
        a += swapped;
    }
    string b = a;
    for (char& c : b) c = (c == 'a') ? 'b' : 'a';
    assert(a != b);
    for (uint64_t base : {131ULL, 1000003ULL, 0x9E3779B97F4A7C15ULL}) {  // all odd
        assert(overflowHash(a, base) == overflowHash(b, base));
    }
    assert(doubleHash(a, base1, base2) != doubleHash(b, base1, base2));
    cout << "All tests passed\n";
}
```

## 6. Prefix hashes: compare any two substrings in O(1)

[Prefix sums](../05-core-patterns/06-prefix-sums.md) give the sum of any range by one subtraction. Prefix hashes do the same for substrings.

Store `h[i]`, the hash of the first `i` characters. Use the digits `"31415"` with base 10 and no modulus, so you can see the idea:

```text
i      0   1    2     3      4       5
h[i]   0   3   31   314   3141   31415
```

What is the substring of length 3 that starts at index 1? It is `"141"`. `h[4] = 3141` holds it, but with an extra `3` in front. That `3` is `h[1]`, moved up 3 places:

```text
h[4]            = 3 1 4 1
h[1] * 10^3     = 3 0 0 0
difference      =   1 4 1
```

The general rule, with `pw[k] = B^k mod p`:

```text
hash(start, len) = (h[start + len] - h[start] * pw[len]) mod p
```

The result is the hash of that substring as if it stood alone. So two substrings at **different positions** can be compared directly. They must have the same length, the same base and the same modulus.

**Palindrome test.** A palindrome reads the same in both directions. Also hash `r`, the reversed string. With `n` the length of `s`, the piece of `s` at `start`, read backwards, is the piece of `r` at `n - start - len`. The piece is a palindrome when these two hashes are equal. In `"banana"` (reversed: `"ananab"`), `"ana"` at 1 matches `r` at `6 - 1 - 3 = 2`.

### A reusable class

This class answers three questions. Are two substrings equal? How long is their common start? Which comes first in dictionary order?

The **longest common prefix** of two substrings is the longest start they share. Binary search finds it: if the first `k` characters are equal, the first `k - 1` are equal too. After it, one more character decides the order.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class PrefixHash {
public:
    explicit PrefixHash(const string& text) : s(text), h(text.size() + 1, 0), pw(text.size() + 1, 1) {
        for (int i = 0; i < (int)s.size(); i++) {
            h[i + 1] = (mul(h[i], base()) + (unsigned char)s[i] + 1) % MOD;
            pw[i + 1] = mul(pw[i], base());
        }
    }

    // Hash of the len characters from start. Needs 0 <= start and start + len <= size.
    long long get(int start, int len) const {
        long long value = h[start + len] - mul(h[start], pw[len]);
        return value < 0 ? value + MOD : value;
    }

    // Length of the common prefix of this[a..] and other[b..]. Needs valid start positions.
    int commonPrefix(int a, const PrefixHash& other, int b) const {
        int low = 0, high = min((int)s.size() - a, (int)other.s.size() - b);
        while (low < high) {
            int mid = low + (high - low + 1) / 2;
            if (get(a, mid) == other.get(b, mid)) low = mid;
            else high = mid - 1;
        }
        return low;
    }

    // Compares two substrings of this string: negative, zero or positive, like strcmp.
    int compare(int a, int lenA, int b, int lenB) const {
        int shared = min({commonPrefix(a, *this, b), lenA, lenB});
        if (shared == min(lenA, lenB)) return lenA - lenB;  // one is a prefix of the other
        return (unsigned char)s[a + shared] - (unsigned char)s[b + shared];
    }

private:
    static constexpr long long MOD = (1LL << 61) - 1;  // a prime

    static long long mul(long long x, long long y) {
        return (long long)((__int128)x * y % MOD);
    }

    // One random base for the whole program, so that two objects can be compared.
    static long long base() {
        static const long long chosen = [] {
            mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
            return uniform_int_distribution<long long>(257, MOD - 2)(rng);
        }();
        return chosen;
    }

    string s;
    vector<long long> h, pw;
};

int main() {
    PrefixHash banana("banana"), bandana("bandana"), empty("");
    assert(banana.get(1, 3) == banana.get(3, 3));  // "ana" and "ana"
    assert(banana.get(0, 3) != banana.get(1, 3));  // "ban" and "ana"
    assert(banana.get(0, 3) == bandana.get(0, 3));
    assert(banana.get(2, 0) == empty.get(0, 0));
    assert(banana.commonPrefix(0, bandana, 0) == 3);
    assert(banana.commonPrefix(1, banana, 3) == 3);
    assert(banana.compare(1, 3, 3, 3) == 0);
    assert(banana.compare(1, 3, 1, 5) < 0);  // "ana" before "anana"
    assert(banana.compare(0, 2, 1, 2) > 0);  // "ba" after "an"
    PrefixHash reversed("ananab");           // "banana" backwards
    assert(banana.get(1, 3) == reversed.get(2, 3));  // "ana" is a palindrome

    // Randomized test against std::string.
    mt19937 rng(11);
    auto sign = [](int x) { return (x > 0) - (x < 0); };
    for (int round = 0; round < 300; round++) {
        string text(1 + rng() % 30, 'a');
        for (char& c : text) c += rng() % 2;  // two letters give many equal pieces
        PrefixHash hashed(text);
        int n = text.size();
        for (int query = 0; query < 100; query++) {
            int a = rng() % n, b = rng() % n;
            int lenA = rng() % (n - a + 1), lenB = rng() % (n - b + 1);
            string x = text.substr(a, lenA), y = text.substr(b, lenB);
            if (lenA == lenB) assert((hashed.get(a, lenA) == hashed.get(b, lenB)) == (x == y));
            assert(sign(hashed.compare(a, lenA, b, lenB)) == sign(x.compare(y)));
            int shared = 0;
            while (a + shared < n && b + shared < n && text[a + shared] == text[b + shared]) shared++;
            assert(hashed.commonPrefix(a, hashed, b) == shared);
        }
    }
    cout << "All tests passed\n";
}
```

Building takes O(n) time and space. `get` is O(1). `commonPrefix` and `compare` are O(log n).

## 7. Binary search plus hash

Many hard problems ask for the **longest** length `L` that has some property, such as "some substring of length `L` appears twice".

Look at `"banana"`:

| L | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| A substring of length L appears twice? | yes (`a`) | yes (`an`) | yes (`ana`) | no | no |

The answers are all "yes" and then all "no". It cannot be otherwise: if a piece of length 3 appears twice, its first 2 characters also appear twice. A property with this shape is **monotonic**, so you can [binary search](../04-sorting-searching/07-binary-search-on-answer.md) for the last "yes".

For one fixed `L`, a rolling hash checks all windows in O(n) expected time. Binary search tries about `log n` values of `L`. The total is O(n log n).

**Test the monotonic property before you use this.** "A palindrome of length L exists" is not monotonic: `"aba"` has one of length 3 but none of length 2. "An echo substring `a + a` of length L exists" is not either: `"abcabc"` has one of length 6 and none of length 4.

## 8. Solved problems

### P1. Repeated DNA Sequences ([LeetCode 187](https://leetcode.com/problems/repeated-dna-sequences/), Medium)

**Problem:** A string uses only the letters `A`, `C`, `G` and `T`. Return every substring of length 10 that appears more than once. List each one once, in any order.

**Example:** `s = "AAAAACCCCCAAAAACCCCCCAAAAAGGGTTT"` gives `["AAAAACCCCC", "CCCCCAAAAA"]`. For the dry run, shrink the length from 10 to 3: in `s = "GACGAC"`, the answer is `["GAC"]`.

**Pattern:** Rolling hash

**How to recognize it:** "Substrings of one fixed length" that "appear more than once". That is a fixed window plus a map of hashes. The alphabet has only 4 letters, so a whole window of 10 letters fits in one integer.

**Brute force:** Compare every pair of windows, O(n^2 * 10). Putting each window into a hash set as a string is O(10 * n) on average and also passes here. The rolling code matters more when the window is long.

**Key idea:** Give each letter 2 bits: `A = 0`, `C = 1`, `G = 2`, `T = 3`. A window is then a number in base 4 with 20 bits. Shift left by 2, add the new letter, and cut everything above 20 bits. The old letter falls off. There are no collisions, because different windows give different numbers. A value of 0 is safe here, because all complete windows have the same length.

**Dry run:** window length 3 (6 bits, so keep `code % 64`) on `"GACGAC"`.

| i | Letter | Calculation | code | Full window | Times seen |
|---|---|---|---|---|---|
| 0 | G | 0*4 + 2 | 2 | not full | |
| 1 | A | 2*4 + 0 | 8 | not full | |
| 2 | C | 8*4 + 1 | 33 | `GAC` | 1 |
| 3 | G | (33*4 + 2) % 64 = 134 % 64 | 6 | `ACG` | 1 |
| 4 | A | (6*4 + 0) % 64 | 24 | `CGA` | 1 |
| 5 | C | (24*4 + 1) % 64 = 97 % 64 | 33 | `GAC` | 2, report it |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> findRepeatedDnaSequences(string s) {
        const int LENGTH = 10, MASK = (1 << (2 * LENGTH)) - 1;  // 20 one-bits
        unordered_map<int, int> times;
        vector<string> repeated;
        int code = 0;
        for (int i = 0; i < (int)s.size(); i++) {
            int value = s[i] == 'A' ? 0 : s[i] == 'C' ? 1 : s[i] == 'G' ? 2 : 3;
            code = ((code << 2) | value) & MASK;  // the mask drops the letter that left
            // "== 2" reports each sequence once, however often it appears.
            if (i >= LENGTH - 1 && ++times[code] == 2) repeated.push_back(s.substr(i - LENGTH + 1, LENGTH));
        }
        return repeated;
    }
};

int main() {
    Solution solution;
    auto run = [&](const string& s) {
        vector<string> result = solution.findRepeatedDnaSequences(s);
        sort(result.begin(), result.end());
        return result;
    };
    assert((run("AAAAACCCCCAAAAACCCCCCAAAAAGGGTTT") == vector<string>{"AAAAACCCCC", "CCCCCAAAAA"}));
    assert(run("ACGT").empty());  // shorter than 10
    assert((run("AAAAAAAAAAA") == vector<string>{"AAAAAAAAAA"}));    // two overlapping copies
    assert((run("AAAAAAAAAAAAA") == vector<string>{"AAAAAAAAAA"}));  // four copies, reported once
    assert(run("CAAAAAAAAAG").empty());                              // "CA...A" differs from "A...AG"
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time on average, because each letter costs one shift and one hash map operation. The map holds at most `min(n, 4^10)` codes, which is the extra space, apart from the output.

**Edge cases:** a string shorter than 10; copies that overlap; a sequence that appears many times.

**Follow-up:** "What if the length were 1000?" The code no longer fits in an integer. Use a modular rolling hash with a large modulus, and compare characters on a hit if the answer must be exact.

### P2. Rabin-Karp multiple pattern search (Classic, Medium)

**Problem:** Given a text and a list of non-empty patterns, return every pair `(start, patternIndex)` such that that pattern appears in the text at that start. Sort the pairs by start, then by index.

**Example:** `text = "abracadabra"`, patterns `["abra", "cada", "dab", "zzz"]` gives `(0,0), (4,1), (6,2), (7,0)`. For example, `(7,0)` means `"abra"` starts at index 7.

**Pattern:** Rolling hash

**How to recognize it:** "Search for many words at once" in one text, where many words have the **same length**. One window hash can be looked up among all of them in O(1) on average.

**Brute force:** Search for each pattern separately and compare at every position. For `k` patterns of length `m` this is O(k * n * m).

**Key idea:** Turn the question around. Do not ask "is pattern j at this position?" for each j. Put all pattern hashes into a map. Then ask once: "is the window hash in the map?" Patterns of different lengths need different windows, so group them by length and make one pass per length.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MultiPatternSearch {
    static constexpr long long MOD = (1LL << 61) - 1;
    static long long mul(long long a, long long b) { return (long long)((__int128)a * b % MOD); }

public:
    static vector<pair<int, int>> find(const string& text, const vector<string>& patterns) {
        mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
        long long base = uniform_int_distribution<long long>(257, MOD - 2)(rng);
        auto add = [&](long long h, char c) { return (mul(h, base) + (unsigned char)c + 1) % MOD; };

        // length -> (pattern hash -> indexes of the patterns with that hash)
        map<int, unordered_map<long long, vector<int>>> groups;
        for (int j = 0; j < (int)patterns.size(); j++) {
            long long h = 0;
            for (char c : patterns[j]) h = add(h, c);
            groups[(int)patterns[j].size()][h].push_back(j);
        }

        vector<pair<int, int>> matches;
        int n = text.size();
        for (const auto& [length, table] : groups) {
            if (length > n) continue;
            long long high = 1, window = 0;
            for (int i = 1; i < length; i++) high = mul(high, base);
            for (int i = 0; i < length; i++) window = add(window, text[i]);
            for (int start = 0; start + length <= n; start++) {
                auto found = table.find(window);
                if (found != table.end()) {
                    for (int j : found->second)
                        if (text.compare(start, length, patterns[j]) == 0) matches.push_back({start, j});
                }
                if (start + length == n) break;
                window = (window - mul((unsigned char)text[start] + 1, high) + MOD) % MOD;
                window = add(window, text[start + length]);
            }
        }
        sort(matches.begin(), matches.end());
        return matches;
    }
};

int main() {
    using Result = vector<pair<int, int>>;
    assert((MultiPatternSearch::find("abracadabra", {"abra", "cada", "dab", "zzz"})
            == Result{{0, 0}, {4, 1}, {6, 2}, {7, 0}}));
    assert(MultiPatternSearch::find("abc", {}).empty());
    assert(MultiPatternSearch::find("", {"a"}).empty());
    assert(MultiPatternSearch::find("abc", {"abcd"}).empty());
    // Overlaps, a repeated pattern, and one pattern that is a prefix of another.
    assert((MultiPatternSearch::find("aaa", {"aa", "a", "aa"})
            == Result{{0, 0}, {0, 1}, {0, 2}, {1, 0}, {1, 1}, {1, 2}, {2, 1}}));
    cout << "All tests passed\n";
}
```

**Complexity:** Let `n` be the text length, `M` the total pattern length, `d` the number of different lengths and `z` the number of matches. Expected time is O(M + d * n) for hashing, plus the total length of the matches for the character checks, plus O(z log z) for sorting. Space is O(M) at most for the groups, plus the output.

**Edge cases:** no patterns; a pattern longer than the text; the same pattern twice.

**Follow-up:** "What if every pattern has a different length?" Then `d` is large and you read the text many times (`d` can reach about `sqrt(2 * M)`). [Aho-Corasick](05-aho-corasick.md) reads the text once, whatever the lengths are.

### P3. Distinct Echo Substrings ([LeetCode 1316](https://leetcode.com/problems/distinct-echo-substrings/), Hard)

**Problem:** An **echo** is a substring of the form `a + a`, some non-empty piece written twice. Count the different echo substrings of `text` (length up to 2000, lowercase letters).

**Example:** `"abcabcabc"` gives `3`: `"abcabc"`, `"bcabca"` and `"cabcab"`.

**Pattern:** Rolling hash

**How to recognize it:** "Written as a + a" means two **neighbouring** substrings that must be equal. "Distinct" means a set. With `n = 2000` there are about 10^6 choices of start and half length, so each choice must be checked in O(1).

**Brute force:** For every start and half length, compare the halves character by character. That is O(n^3) in the worst case, for example on a string of one repeated letter, and storing the strings in a set costs even more.

**Key idea:** With prefix hashes, "are these two halves equal?" is one comparison. Two echoes of different lengths can never be the same string. So handle one half length at a time, with its own set of half hashes. The half decides the whole echo.

Do not binary search on the length here: echoes are not monotonic ([section 7](#7-binary-search-plus-hash)).

**Dry run:** half length 3 on `"abcabcabc"`.

| Start | First half | Second half | Equal? | New? | Count |
|---|---|---|---|---|---|
| 0 | `abc` | `abc` | yes | yes | 1 |
| 1 | `bca` | `bca` | yes | yes | 2 |
| 2 | `cab` | `cab` | yes | yes | 3 |
| 3 | `abc` | `abc` | yes | no, seen at start 0 | 3 |

Half lengths 1, 2 and 4 find no equal halves, so the answer is 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static constexpr long long MOD = (1LL << 61) - 1;
    static long long mul(long long a, long long b) { return (long long)((__int128)a * b % MOD); }

public:
    int distinctEchoSubstrings(string text) {
        int n = text.size();
        mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
        long long base = uniform_int_distribution<long long>(257, MOD - 2)(rng);
        vector<long long> h(n + 1, 0), pw(n + 1, 1);
        for (int i = 0; i < n; i++) {
            h[i + 1] = (mul(h[i], base) + text[i]) % MOD;
            pw[i + 1] = mul(pw[i], base);
        }
        auto get = [&](int start, int len) {
            return (h[start + len] - mul(h[start], pw[len]) + MOD) % MOD;
        };

        int count = 0;
        for (int half = 1; 2 * half <= n; half++) {
            unordered_set<long long> seen;  // halves of the echoes of this length
            for (int start = 0; start + 2 * half <= n; start++) {
                long long first = get(start, half);
                if (first == get(start + half, half) && seen.insert(first).second) count++;
            }
        }
        return count;
    }
};

int main() {
    Solution solution;
    assert(solution.distinctEchoSubstrings("abcabcabc") == 3);
    assert(solution.distinctEchoSubstrings("leetcodeleetcode") == 2);  // "ee" and the whole text
    assert(solution.distinctEchoSubstrings("a") == 0);
    assert(solution.distinctEchoSubstrings("aaaa") == 2);  // "aa" and "aaaa", each counted once
    assert(solution.distinctEchoSubstrings("abba") == 1);  // only "bb"
    assert(solution.distinctEchoSubstrings("aba") == 0);   // the two a's are not neighbours
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time on average, because each of the O(n^2) pairs costs O(1). Space is O(n) for the prefix arrays and for one set at a time. A collision is possible in theory, but very unlikely with this modulus and a random base.

**Edge cases:** one character; all characters equal; equal halves that are not next to each other.

**Follow-up:** "Can you test the halves without hashes?" For a fixed `half`, walk `j` and count how many positions in a row satisfy `text[j] == text[j + half]`. Whenever the count is at least `half`, the first half of an echo ends at `j`. This test is exact. You still need hashes, or a [suffix array](06-suffix-arrays-and-lcp.md), to count only distinct ones cheaply.

### P4. Longest Duplicate Substring ([LeetCode 1044](https://leetcode.com/problems/longest-duplicate-substring/), Hard)

**Problem:** Given a lowercase string of length 2 to 30,000, return a longest substring that occurs at least twice. The two occurrences may overlap. Return `""` if no substring repeats.

**Example:** `s = "banana"` gives `"ana"`. It starts at index 1 and again at index 3.

**Pattern:** Rolling hash, Binary search on answer

**How to recognize it:** "Longest" plus "occurs twice". If length `L` works, length `L - 1` works too, so binary search applies. An `n * n` table has 9 * 10^8 cells, which is too much.

**Brute force:** Try every length from long to short, and put all substrings of that length into a set. One length costs O(n * L), so the total is O(n^3).

**Key idea:** Binary search the length. For a fixed length, roll a hash over all windows and remember where each hash first appeared. When a hash appears again, compare the characters. So the returned string is always a real duplicate.

**Dry run:** `"banana"`. `low` is the longest length known to work, `high` the longest still possible.

| low | high | mid | Windows of length mid | Duplicate? | New range |
|---|---|---|---|---|---|
| 0 | 5 | 3 | `ban`, `ana`, `nan`, `ana` | yes, at start 3 | 3 to 5 |
| 3 | 5 | 4 | `bana`, `anan`, `nana` | no | 3 to 3 |

The length is 3, and the copy found at start 3 is `"ana"`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static constexpr long long MOD = (1LL << 61) - 1;
    static long long mul(long long a, long long b) { return (long long)((__int128)a * b % MOD); }

    // Start of a window of length len that also appeared earlier, or -1.
    static int findRepeat(const string& s, int len, long long base) {
        long long high = 1, window = 0;
        for (int i = 1; i < len; i++) high = mul(high, base);
        for (int i = 0; i < len; i++) window = (mul(window, base) + s[i]) % MOD;
        unordered_map<long long, int> firstStart{{window, 0}};
        for (int start = 1; start + len <= (int)s.size(); start++) {
            window = (window - mul(s[start - 1], high) + MOD) % MOD;
            window = (mul(window, base) + s[start + len - 1]) % MOD;
            auto [entry, isNew] = firstStart.emplace(window, start);
            if (!isNew && s.compare(entry->second, len, s, start, len) == 0) return start;
        }
        return -1;
    }

public:
    string longestDupSubstring(string s) {
        mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
        long long base = uniform_int_distribution<long long>(257, MOD - 2)(rng);
        int low = 0, high = (int)s.size() - 1, bestStart = 0;
        while (low < high) {
            int mid = low + (high - low + 1) / 2;  // round up, because "low = mid" must make progress
            int start = findRepeat(s, mid, base);
            if (start >= 0) low = mid, bestStart = start;
            else high = mid - 1;
        }
        return s.substr(bestStart, low);
    }
};

int main() {
    Solution solution;
    assert(solution.longestDupSubstring("banana") == "ana");
    assert(solution.longestDupSubstring("abcd") == "");
    assert(solution.longestDupSubstring("aa") == "a");
    assert(solution.longestDupSubstring("aaaaa") == "aaaa");  // the two copies overlap
    assert(solution.longestDupSubstring("abcxabc") == "abc");

    // Randomized test: compare the length with brute force.
    mt19937 rng(5);
    for (int round = 0; round < 500; round++) {
        string s(2 + rng() % 14, 'a');
        for (char& c : s) c += rng() % 2;
        int best = 0;
        for (int i = 0; i < (int)s.size(); i++)
            for (int j = i + 1; j < (int)s.size(); j++) {
                int k = 0;
                while (j + k < (int)s.size() && s[i + k] == s[j + k]) k++;
                best = max(best, k);
            }
        string answer = solution.longestDupSubstring(s);
        assert((int)answer.size() == best);
        if (best > 0) assert(s.find(answer, s.find(answer) + 1) != string::npos);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) expected time: about `log n` lengths, each O(n) on average. A successful check compares characters once, in O(len). Space is O(n).

**Edge cases:** no repeat at all; one letter repeated; overlapping copies.

**Follow-up:** "The two copies must not overlap." The property is still monotonic. Accept a hit only when `start - firstStart >= len`. Keeping the first start is right, because it is the farthest away. An exact method without hashing uses [suffix arrays](06-suffix-arrays-and-lcp.md).

### P5. Longest Common Subpath ([LeetCode 1923](https://leetcode.com/problems/longest-common-subpath/), Hard)

**Problem:** Cities are numbered `0` to `n - 1`. Each of at least 2 friends has a path, which is an array of cities. Return the length of the longest contiguous piece that appears in **every** path, or 0. All paths together have at most 100,000 cities, and `n` is at most 100,000.

**Example:** `n = 5`, `paths = [[0,1,2,3,4], [2,3,4], [4,0,1,2,3]]` gives `2`: the piece `[2,3]` is in all three.

**Pattern:** Rolling hash, Binary search on answer

**How to recognize it:** "Longest", "contiguous" and "common to all". It is the longest common substring of many strings, where each city is one character. The total size of 10^5 asks for about O(S log S), where `S` is that total.

**Brute force:** Take each piece of the shortest path, of length `k`, and search for it in all other paths. There are O(k^2) pieces, and a naive search for one costs up to O(S * k).

**Key idea:** If a common piece of length `L` exists, so does one of length `L - 1`. For a fixed `L`, keep the set of window hashes of the first path. For each next path, keep only the hashes that it also has. `L` works if the set never becomes empty.

You cannot cheaply verify each candidate in every path, so the hash must be strong. With a modulus near 10^9, two paths of 50,000 cities give up to about 2.5 * 10^9 pairs of different windows, so a few false common hashes would be expected in **one** check. With `2^61 - 1`, that chance is tiny.

**Dry run:** the example. The shortest path has length 3, so the answer is from 0 to 3.

| L | After path 0 | After path 1 | After path 2 | Works? | New range |
|---|---|---|---|---|---|
| 2 | `01, 12, 23, 34` | `23, 34` | `23` | yes | 2 to 3 |
| 3 | `012, 123, 234` | `234` | empty | no | 2 to 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static constexpr long long MOD = (1LL << 61) - 1;
    static long long mul(long long a, long long b) { return (long long)((__int128)a * b % MOD); }

    static bool hasCommon(const vector<vector<int>>& paths, int len, long long base) {
        long long high = 1;
        for (int i = 1; i < len; i++) high = mul(high, base);
        unordered_set<long long> common;  // windows present in all paths seen so far
        for (int p = 0; p < (int)paths.size(); p++) {
            const vector<int>& path = paths[p];
            unordered_set<long long> kept;
            long long window = 0;
            for (int i = 0; i < (int)path.size(); i++) {
                if (i >= len) window = (window - mul(path[i - len] + 1, high) + MOD) % MOD;
                window = (mul(window, base) + path[i] + 1) % MOD;
                if (i >= len - 1 && (p == 0 || common.count(window))) kept.insert(window);
            }
            common = move(kept);
            if (common.empty()) return false;
        }
        return true;
    }

public:
    int longestCommonSubpath(int n, vector<vector<int>>& paths) {
        mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
        // The base is larger than every value (cities are stored as 1..n).
        long long base = uniform_int_distribution<long long>(n + 1LL, MOD - 2)(rng);
        int low = 0, high = INT_MAX;
        for (const auto& path : paths) high = min(high, (int)path.size());
        while (low < high) {
            int mid = low + (high - low + 1) / 2;
            if (hasCommon(paths, mid, base)) low = mid;
            else high = mid - 1;
        }
        return low;
    }
};

int main() {
    Solution solution;
    auto run = [&](int n, vector<vector<int>> paths) { return solution.longestCommonSubpath(n, paths); };
    assert(run(5, {{0, 1, 2, 3, 4}, {2, 3, 4}, {4, 0, 1, 2, 3}}) == 2);
    assert(run(3, {{0}, {1}, {2}}) == 0);
    assert(run(5, {{0, 1, 2, 3, 4}, {4, 3, 2, 1, 0}}) == 1);  // direction matters
    assert(run(5, {{1, 2, 3, 4}, {1, 2, 3, 4}}) == 4);        // the whole path
    assert(run(3, {{1, 2, 1, 2, 1}, {2, 1, 2}}) == 3);
    assert(run(5, {{1, 2, 3}, {2, 3, 4}, {1, 2, 4}}) == 1);   // [2,3] is missing from the third
    cout << "All tests passed\n";
}
```

**Complexity:** Let `S` be the total length and `k` the shortest length. One check is O(S) on average, and there are O(log k) checks, so the expected time is O(S log k). The sets take O(S) space at most.

**Edge cases:** no shared city (answer 0); paths of length 1; the same piece several times in one path (the set counts it once).

**Follow-up:** "Can you do it without any collision risk?" Yes, with a [suffix array](06-suffix-arrays-and-lcp.md) or a [suffix automaton](07-suffix-automaton-and-suffix-tree.md) over the paths. Both are much longer to write.

## Common pitfalls

1. **Giving a letter the value 0.** With `c - 'a'`, the strings `"b"` and `"ab"` hash alike. Use `c - 'a' + 1` or `(unsigned char)c + 1`. Zero is safe only if you never compare different lengths.
2. **A negative remainder.** `h = (h - out * high) % MOD` can be negative. Write `(h - out * high % MOD + MOD) % MOD`.
3. **Overflow in the product.** Two values near 10^9 need `long long`. Two values near `2^61` need `__int128`. With `int`, the result is wrong.
4. **Mixing up the two powers.** The rolling update removes a character with `B^(m-1)`. The prefix formula uses `pw[len]`, which is `B^len`.
5. **Comparing hashes made differently.** Both sides need the same base, modulus and character values. If each object picks its own random base, equal strings look different.
6. **Trusting a weak hash.** One modulus near 10^9 with 10^5 stored hashes will probably collide. A fixed base, or modulus `2^64`, can be attacked. Use `2^61 - 1` with a random base, or double hashing.
7. **Cutting substrings anyway.** `set<string>` with `s.substr(i, len)` copies `len` characters each time. Store the hash, or the start index.
8. **Binary search on a property that is not monotonic.** Check the "L implies L - 1" step first. Palindromes and echoes fail it ([section 7](#7-binary-search-plus-hash)).

## Practice list

- [ ] [Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) (LeetCode 28, Easy): write Rabin-Karp for one pattern, with the character check.
- [ ] [Repeated String Match](https://leetcode.com/problems/repeated-string-match/) (LeetCode 686, Medium): repeat `a` until it is at least as long as `b`, allow one more copy, then search.
- [ ] [Check If a String Contains All Binary Codes of Size K](https://leetcode.com/problems/check-if-a-string-contains-all-binary-codes-of-size-k/) (LeetCode 1461, Medium): a window of `k` bits is an exact integer.
- [ ] [Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/) (LeetCode 718, Medium): binary search the length, then look for a shared window hash.
- [ ] [Longest Repeating Substring](https://leetcode.com/problems/longest-repeating-substring/) (LeetCode 1062, Medium, Premium): the same method as P4.
- [ ] [Longest Happy Prefix](https://leetcode.com/problems/longest-happy-prefix/) (LeetCode 1392, Hard): grow a prefix hash and a suffix hash together.
- [ ] [Shortest Palindrome](https://leetcode.com/problems/shortest-palindrome/) (LeetCode 214, Hard): find the longest palindromic prefix with a forward and a backward hash.
- [ ] [Longest Chunked Palindrome Decomposition](https://leetcode.com/problems/longest-chunked-palindrome-decomposition/) (LeetCode 1147, Hard): cut off the shortest equal prefix and suffix, again and again.
- [ ] [Find Substring With Given Hash Value](https://leetcode.com/problems/find-substring-with-given-hash-value/) (LeetCode 2156, Hard): the weights grow to the right, so roll from the end of the string.

## Interview questions

<details>
<summary><strong>Q1. What are the average and worst-case costs of Rabin-Karp?</strong></summary>

With a good hash and few matches, the expected time is O(n + m). Each real match costs O(m) to verify, and many false hits cost the same, so the worst case is O(n * m). A string of all `a` searched for a shorter string of all `a` reaches it. If I skip verification, it is always O(n + m), but the answer can be wrong with a small probability.

</details>

<details>
<summary><strong>Q2. Why a prime modulus and a random base?</strong></summary>

The difference of two string hashes is a polynomial in the base. Modulo a prime, it has at most as many roots as its degree, which is below the string length. So a random base makes any fixed pair collide with probability at most about length divided by modulus. A fixed base lets someone prepare colliding inputs in advance.

</details>

<details>
<summary><strong>Q3. You store 100,000 substring hashes modulo 10^9+7 in a set. Is that safe?</strong></summary>

No. A set compares every pair in effect, and there are about 5 * 10^9 pairs, more than the modulus. I should expect several collisions. I would use the modulus 2^61 - 1, or two moduli together, or verify the characters on each hit.

</details>

<details>
<summary><strong>Q4. When would you choose KMP over Rabin-Karp?</strong></summary>

For one pattern in one text, KMP is exact and linear in the worst case, and it never moves back in the text. Rabin-Karp is better when I must compare many arbitrary substrings, search many patterns of one length, or combine search with binary search. It also extends easily to two dimensions, by hashing rows and then hashing the row hashes.

</details>

<details>
<summary><strong>Q5. How do you compare two substrings in dictionary order with hashes?</strong></summary>

I binary search the length of their longest common prefix, comparing prefix hashes in O(1) each time. Then I compare the one character after it. If only one substring ends there, the shorter one comes first. If both end there, they are equal. The total is O(log n) per comparison.

</details>
