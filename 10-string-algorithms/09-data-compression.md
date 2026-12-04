# Data Compression

> **Level:** Advanced · **Priority:** T3 · **Time:** 150 min · **Read first:** [Classic greedy algorithms](../06-recursion-backtracking-greedy/07-greedy-classics.md), [Suffix arrays and LCP](06-suffix-arrays-and-lcp.md) · **Next:** [Number basics](../11-math-geometry-games/01-number-basics.md)

Compression writes the same information with fewer bits. This chapter shows the classic methods, how to choose one, and how to test that you get the original back.

## Quick revision

- **Lossless** compression gives back exactly the original. **Lossy** compression drops some detail. This chapter is lossless only.
- No lossless method can shrink **every** input. There are fewer short bit strings than long ones.
- Compression removes **waste**: runs, uneven symbol counts, repeats, or predictable neighbours.
- **Run-length encoding (RLE):** write each run as (count, symbol). It can double the size of data that has no runs.
- **Entropy** `H = sum of p * log2(1/p)` is the lowest average number of bits per symbol, when each symbol is drawn independently with probability `p`.
- **Huffman coding:** merge the two rarest nodes until one tree is left. With two or more different symbols, the average length `L` obeys `H <= L < H + 1`.
- A Huffman file needs the **tree or the code lengths**, and the original length, so that padding bits are not decoded.
- **Canonical Huffman:** send only the code lengths. Both sides build the same codes from them.
- **LZ77:** write "go back `offset`, copy `length`, then add one character". The copy may overlap itself.
- **LZ78 and LZW:** both sides build the same dictionary while they work, so the dictionary is never sent.
- **LZW trap:** the decoder can receive the code it is about to create. That entry is `previous + previous[0]`.
- **Burrows-Wheeler transform (BWT):** sort all rotations and keep the last column. It shrinks nothing, but it groups similar characters.
- **Move-to-front (MTF):** turns clusters of equal characters into many zeros.
- The idea of **bzip2:** BWT, then MTF, then run-length coding, then Huffman coding.
- Test every method with a **round trip**: `decode(encode(x)) == x`.

## How to recognize it

Ask these four questions first.

1. Must you produce a **smaller form** of some data?
2. Must the original be **rebuilt** from that form alone, or from that form plus rules both sides know?
3. Are **you** free to choose the format?
4. Does the data have waste: runs, uneven counts or repeats?

Yes to questions 1 to 3: use the first table. A fixed format (question 3 is no) usually means a string, stack or DP exercise: see the second table.

| Words in the problem | What they tell you |
|---|---|
| "runs", "the same value many times in a row", "mostly zeros" | Run-length encoding |
| "frequencies are known", "variable-length codes", "no code is a prefix of another" | Huffman coding |
| "send as little of the code table as possible" | Canonical Huffman codes |
| "the lower limit", "best possible average bits per symbol" | Entropy |
| "repeated substrings", "refer back to earlier text", "(distance, length)", "sliding dictionary" | LZ77 |
| "build a dictionary while reading", "the dictionary is not sent" | LZ78 or LZW |
| "reversible rearrangement", "sorted rotations", "last column" | Burrows-Wheeler transform |
| "recently used items should get small numbers" | Move-to-front |
| "pack values that need 3 bits", "write single bits to a file" | Bit-level input and output |
| "looks random", "already compressed" | Store it as it is |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "compress the character array in place" with a given format | [Two pointers: same direction](../05-core-patterns/02-two-pointers-same-direction.md) | The format is fixed. The skill is read and write indexes. |
| Expand a nested form such as `3[a2[c]]` | [Stacks for expressions](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) | You parse brackets inside brackets. |
| "**shortest** encoding" where you choose how to split the string or what to delete | [Interval DP](../09-dynamic-programming/09-interval-dp.md) or another DP | Taking the longest repeat first can be wrong. |
| Join a list of strings into one string and split it again | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | A length before each string is enough. Nothing needs to shrink. |
| "coordinate compression", "replace values by their ranks" | [Transform the input](../05-core-patterns/21-transform-the-input.md) | It makes the numbers small. It cannot give the old values back without the table. |
| Cheapest merge order, but only **neighbours** may merge | [Interval DP](../09-dynamic-programming/09-interval-dp.md) | Huffman may merge any two nodes. A fixed order removes that freedom. |

## 1. Why compression works

Think of lecture notes. You write "x5" instead of drawing a thing five times. This works because the lecture has **waste**, and you remember your own rules.

The same idea on 8 characters:

```text
AAAABBCD      8 characters * 8 bits = 64 bits
```

Only four different characters appear. So 2 bits each are enough: 16 bits. `A` appears most, so you can give it an even shorter code. With `A = 0`, `B = 10`, `C = 110`, `D = 111` the text needs 14 bits. No code is the start of another (a **prefix code**), so the bits need no separators. (You must also tell the reader the codes. [P2](#p2-huffman-encode-and-decode-classic-medium) counts that cost.)

| Kind of waste | Example | Method |
|---|---|---|
| Runs of one symbol | white areas in a scanned page | RLE |
| Uneven counts | `e` is more common than `z` in English | Huffman coding |
| Repeated pieces | the same tag again and again in an HTML file | LZ77, LZ78, LZW |
| Context: neighbours predict a symbol | `u` almost always follows `q` in English | BWT |

The **decoder** knows only the compressed data and the fixed rules. So every choice of the **encoder** must be written down, or be something the decoder can work out.

### No method can shrink everything

There are `2^n` bit strings of length `n`. There are only `2^n - 1` bit strings **shorter** than `n` (1 + 2 + 4 + ... + 2^(n-1)). A lossless method must give different inputs different outputs. So at least one input of length `n` does not get shorter. (This is the **pigeonhole principle**.)

It is even stronger: **if a method shrinks some input, it makes some other input longer.** Suppose it shrinks `x` to `m` bits and grows nothing. The inputs of at most `m` bits then already use up every output of at most `m` bits. No output is left for `x`.

## 2. Entropy: the limit

Suppose each symbol is picked at random, independently of the others, and symbol `i` has probability `p_i`. The **entropy** is

```text
H = sum over all symbols of  p_i * log2(1 / p_i)     bits per symbol
```

`log2(1 / p)` is the "fair" length of a symbol, and `H` is the average of these lengths. For `AAAABBCD`:

```text
symbol        A        B        C        D
p            1/2      1/4      1/8      1/8
log2(1/p)     1        2        3        3
H = 1/2 * 1 + 1/4 * 2 + 1/8 * 3 + 1/8 * 3 = 1.75 bits per symbol
```

No lossless code can use fewer than `H` bits per symbol on average for such a source. For 8 symbols that is 14 bits, which is what the codes above reached.

Two warnings:

- Entropy is the limit **for a given model**. This model sees one symbol at a time, so for `ABABAB...` it says 1 bit per symbol. A method that sees the repeat does much better.
- Huffman spends a whole number of bits on each symbol. With `p = 0.99` and `0.01`, `H` is about 0.08, but Huffman still spends 1 bit. **Arithmetic coding** codes a whole message as one number, so a symbol can cost a fraction of a bit.

## 3. Bit-level input and output

Files store **bytes** (8 bits). Codes such as `110` are shorter than a byte. So you collect bits and pack them into bytes. A **bit writer** adds bits at the end. A **bit reader** takes them from the front in the same order. Here `put(value, width)` writes the lowest `width` bits of `value`, and the first bit goes into the highest position of a byte.

```text
put(5, 3)    bits so far: 101           bytes: [10100000]
put(1, 1)    bits so far: 1011          bytes: [10110000]
put(3, 6)    bits so far: 1011 000011   bytes: [10110000, 11000000]
get(3) -> 5   bits read so far: 3
get(1) -> 1   bits read so far: 4
get(6) -> 3   bits read so far: 10
```

The last byte has 6 unused bits, called **padding**. The reader cannot tell padding from data. So the format must say how many values there are, or have a special end symbol. [P2](#p2-huffman-encode-and-decode-classic-medium) has both classes in code and tests this sequence.

### The round-trip test

A **round-trip test** encodes data, decodes it and compares the result with the original. Every method here has one. Feed it empty input, a run longer than any count field, all 256 byte values, and many random inputs over a small alphabet (these create repeats). A round trip alone is not enough, because "copy the input" passes it. So also check an exact output or a size that you worked out by hand.

## 4. LZ77: point back at what you saw

Instead of writing a repeated piece again, write where you saw it: "go back 3, copy 4". LZ77 writes tokens `(offset, length, next)`: go back `offset` characters, copy `length` characters from there, then add the character `next`.

The encoder looks for the longest match that **starts** in the last `W` characters, called the **sliding window**. Here is `aacaacab`:

| Step | Position | Already written | Still to encode | Longest match | Token | Covers |
|---|---|---|---|---|---|---|
| 1 | 0 | (nothing) | `aacaacab` | none | (0, 0, a) | `a` |
| 2 | 1 | `a` | `acaacab` | offset 1, length 1 | (1, 1, c) | `ac` |
| 3 | 3 | `aac` | `aacab` | offset 3, length 4 | (3, 4, b) | `aacab` |

In step 3 the length (4) is larger than the offset (3). The copy **overlaps itself**. It works because the decoder copies one character at a time. From `aac` it builds `aaca`, `aacaa`, `aacaac` and `aacaaca`. The last copy reads the `a` that the first copy wrote. Then it adds `b`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Token = tuple<int, int, char>;  // {offset, length, next}

vector<Token> lz77Encode(const string& text, int window = 4096, int maxLength = 15) {
    vector<Token> tokens;
    int n = text.size();
    for (int pos = 0; pos < n;) {
        int bestOffset = 0, bestLength = 0;
        int limit = min(maxLength, n - pos - 1);  // one character must remain for "next"
        for (int offset = 1; offset <= min(pos, window); offset++) {
            int length = 0;
            // The source may run past pos: the decoder will have written those characters by then.
            while (length < limit && text[pos + length - offset] == text[pos + length]) length++;
            if (length > bestLength) {
                bestLength = length;
                bestOffset = offset;
            }
        }
        tokens.push_back({bestOffset, bestLength, text[pos + bestLength]});
        pos += bestLength + 1;
    }
    return tokens;
}

string lz77Decode(const vector<Token>& tokens) {
    string text;
    for (auto [offset, length, next] : tokens) {
        for (int i = 0; i < length; i++) text += text[text.size() - offset];  // one at a time
        text += next;
    }
    return text;
}

int main() {
    assert((lz77Encode("aacaacab") == vector<Token>{{0, 0, 'a'}, {1, 1, 'c'}, {3, 4, 'b'}}));
    assert(lz77Decode(lz77Encode("aacaacab")) == "aacaacab");
    assert((lz77Encode("aaaaaaaa") == vector<Token>{{0, 0, 'a'}, {1, 6, 'a'}}));  // overlap
    assert(lz77Encode("").empty() && lz77Decode({}) == "");

    mt19937 random(11);  // round trip with tiny windows and lengths
    for (int test = 0; test < 500; test++) {
        string text(random() % 60, 'a');
        for (char& c : text) c += random() % 3;
        int window = 1 + random() % 10, maxLength = 1 + random() % 10;
        vector<Token> tokens = lz77Encode(text, window, maxLength);
        for (auto [offset, length, next] : tokens) assert(offset <= window && length <= maxLength);
        assert(lz77Decode(tokens) == text);
    }
    cout << "All tests passed\n";
}
```

**Cost:** this encoder takes O(n * W) time, for window size `W`. For each token, every offset compares at most `bestLength + 1` characters, and the token covers that many. Real compressors use a hash table to test only likely starts. Decoding is O(n).

**When it applies:** repeated pieces close to each other. **DEFLATE**, used by zip, gzip and PNG, is built on this idea. It writes either one plain byte or a (length, distance) pair, with a window of 32 KB, and then Huffman codes the result.

## 5. LZ78, and the road to LZW

LZ78 has no window. It keeps a numbered **dictionary** of phrases. Phrase 0 is empty. At each step it takes the longest known phrase that matches, writes `(its number, next character)`, and adds "phrase + next" as a new entry. Trace of `aababcb`:

| Step | Longest known phrase | Next | Token | New entry |
|---|---|---|---|---|
| 1 | (empty) | a | (0, a) | 1 = `a` |
| 2 | `a` | b | (1, b) | 2 = `ab` |
| 3 | `ab` | c | (2, c) | 3 = `abc` |
| 4 | (empty) | b | (0, b) | 4 = `b` |

The decoder builds the same list from the tokens.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Token = pair<int, char>;  // {number of a known phrase (0 = empty), next character}

vector<Token> lz78Encode(const string& text) {
    map<Token, int> numberOf;  // {shorter phrase, last character} -> phrase number
    vector<Token> tokens;
    int n = text.size();
    for (int pos = 0; pos < n; pos++) {
        int phrase = 0;
        while (pos + 1 < n) {  // always keep one character for "next"
            auto found = numberOf.find({phrase, text[pos]});
            if (found == numberOf.end()) break;
            phrase = found->second;
            pos++;
        }
        tokens.push_back({phrase, text[pos]});
        numberOf.insert({tokens.back(), (int)tokens.size()});  // each token creates one phrase
    }
    return tokens;
}

string lz78Decode(const vector<Token>& tokens) {
    vector<string> phrases = {""};
    string text;
    for (auto [number, next] : tokens) {
        string entry = phrases.at(number) + next;
        text += entry;
        phrases.push_back(entry);
    }
    return text;
}

int main() {
    assert((lz78Encode("aababcb") == vector<Token>{{0, 'a'}, {1, 'b'}, {2, 'c'}, {0, 'b'}}));
    assert(lz78Decode(lz78Encode("aababcb")) == "aababcb");
    assert((lz78Encode("aa") == vector<Token>{{0, 'a'}, {0, 'a'}}));  // input ends inside a phrase
    assert(lz78Encode("").empty() && lz78Decode({}) == "");

    mt19937 random(13);
    for (int test = 0; test < 500; test++) {
        string text(random() % 80, 'a');
        for (char& c : text) c += random() % 3;
        assert(lz78Decode(lz78Encode(text)) == text);
    }
    cout << "All tests passed\n";
}
```

**LZW** is a change to LZ78. The dictionary starts with every single byte. Then the "next character" never needs to be written, and the output is only phrase numbers. [P3](#p3-lzw-encode-and-decode-classic-medium) solves it.

| | LZ77 | LZ78 | LZW |
|---|---|---|---|
| Dictionary | the recent window of the text | phrases, starts with only the empty one | phrases, starts with all single bytes |
| One output item | (offset, length, next) | (phrase number, next) | phrase number |

## 6. Canonical Huffman codes

Many codes share the same **lengths**, so they compress equally well. A **canonical** code picks one by a fixed rule. Then the file stores only the lengths, not the tree.

The rule: sort the symbols by (length, symbol). The first code is all zeros. For each next symbol, add 1 to the previous code. If the length grows, append zeros until the code has the new length.

| Symbol | Length | Code | How |
|---|---|---|---|
| A | 1 | `0` | start with zeros |
| B | 3 | `100` | 0 + 1 = `1`, then append two zeros |
| C | 3 | `101` | previous + 1 |
| D | 3 | `110` | previous + 1 |
| E | 3 | `111` | previous + 1 |

A prefix code with the given lengths exists exactly when the sum of `1 / 2^length` is at most 1 (the **Kraft inequality**). Here it is `1/2 + 4/8 = 1`. A Huffman tree with two or more symbols always gives exactly 1. DEFLATE describes its Huffman codes this way, by their lengths only.

All codes of one length are consecutive numbers, so a fast decoder needs no tree. The simple decoder below just collects bits until they match a code.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// lengths[s] = code length of symbol s, 0 = unused. Each length is at most 63,
// and the lengths must satisfy the Kraft inequality.
vector<string> canonicalCodes(const vector<int>& lengths) {
    vector<pair<int, int>> order;  // {length, symbol}
    for (int s = 0; s < (int)lengths.size(); s++)
        if (lengths[s] > 0) order.push_back({lengths[s], s});
    sort(order.begin(), order.end());
    vector<string> codes(lengths.size());
    uint64_t code = 0;
    int previous = 0;
    for (auto [length, s] : order) {
        code <<= length - previous;
        codes[s] = bitset<64>(code).to_string().substr(64 - length);
        code++;
        previous = length;
    }
    return codes;
}

// bits must be a string of '0' and '1' made with canonicalCodes(lengths).
vector<int> canonicalDecode(const vector<int>& lengths, const string& bits) {
    vector<string> codes = canonicalCodes(lengths);
    map<string, int> symbolOf;
    for (int s = 0; s < (int)codes.size(); s++)
        if (lengths[s] > 0) symbolOf[codes[s]] = s;
    vector<int> message;
    string current;
    for (char bit : bits) {
        current += bit;
        auto found = symbolOf.find(current);
        if (found != symbolOf.end()) {  // prefix code: no longer code starts like this
            message.push_back(found->second);
            current.clear();
        }
    }
    return message;
}

int main() {
    assert((canonicalCodes({1, 3, 3, 3, 3}) == vector<string>{"0", "100", "101", "110", "111"}));
    assert((canonicalCodes({2, 1, 3, 3}) == vector<string>{"10", "0", "110", "111"}));
    assert((canonicalDecode({1, 3, 3, 3, 3}, "1010111") == vector<int>{2, 0, 4}));  // C A E
    assert((canonicalDecode({0, 1}, "00") == vector<int>{1, 1}));                   // one symbol

    vector<int> lengths = {3, 1, 0, 4, 2, 4}, message = {5, 0, 1, 1, 3, 4, 0};  // symbol 2 is unused
    string bits;
    for (int s : message) bits += canonicalCodes(lengths)[s];
    assert(canonicalDecode(lengths, bits) == message);
    cout << "All tests passed\n";
}
```

## 7. Move-to-front and the bzip2 pipeline

**Move-to-front (MTF)** keeps a list of all symbols. For each input symbol it writes the symbol's current position (counting from 0), then moves that symbol to the front. A symbol that repeats is already in front, so it is written as 0. Here is `bbb$aaa`, starting with the list `$ a b`:

```text
read       b      b      b      $      a      a      a
write      2      0      0      1      2      0      0
list after b$a    b$a    b$a    $ba    a$b    a$b    a$b
```

The output `2 0 0 1 2 0 0` has four zeros out of seven. On long texts with clusters, zeros dominate, and uneven counts are exactly what Huffman coding likes.

The input `bbb$aaa` is the Burrows-Wheeler transform of `ababab` ([P4](#p4-burrows-wheeler-transform-classic-hard)). This gives the idea of **bzip2**:

```text
compress:    text -> BWT -> move-to-front -> run-length code the zeros -> Huffman -> file
             (one block at a time)
decompress:  the inverse of each step, in reverse order
```

Real bzip2 adds details, such as a first run-length pass.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// alphabet lists every symbol that may appear, each once, in the starting order.
vector<int> mtfEncode(const string& text, string alphabet) {
    vector<int> positions;
    for (char c : text) {
        size_t at = alphabet.find(c);
        assert(at != string::npos);
        positions.push_back(at);
        alphabet.erase(at, 1);
        alphabet.insert(alphabet.begin(), c);
    }
    return positions;
}

string mtfDecode(const vector<int>& positions, string alphabet) {
    string text;
    for (int at : positions) {
        char c = alphabet.at(at);
        text += c;
        alphabet.erase(at, 1);
        alphabet.insert(alphabet.begin(), c);
    }
    return text;
}

int main() {
    assert((mtfEncode("bbb$aaa", "$ab") == vector<int>{2, 0, 0, 1, 2, 0, 0}));
    assert(mtfDecode({2, 0, 0, 1, 2, 0, 0}, "$ab") == "bbb$aaa");
    assert((mtfEncode("abab", "ab") == vector<int>{0, 1, 1, 1}));  // alternation gives few zeros
    assert(mtfEncode("", "ab").empty());

    mt19937 random(19);
    for (int test = 0; test < 500; test++) {
        string text(random() % 50, 'a');
        for (char& c : text) c += random() % 5;
        assert(mtfDecode(mtfEncode(text, "abcde"), "abcde") == text);
    }
    cout << "All tests passed\n";
}
```

Each symbol costs O(k) time for an alphabet of `k` symbols.

## 8. Solved problems

### P1. Run-length encoding and decoding (Classic, Easy)

**Problem:** Turn a byte string into pairs (count, byte), one byte each, with a count from 1 to 255. Then turn the pairs back into the original.

**Example:** `"aaabcccc"` (8 bytes) becomes `(3,a) (1,b) (4,c)` (6 bytes), because it has three runs. A **run** is a block of equal neighbours.

**Pattern:** Run-length grouping, Data compression

**How to recognize it:** "The same value many times in a row". Only neighbours merge, so one pass is enough.

**Key idea:** From the start of a run, move `end` while the byte is the same **and** the run is shorter than 255, the largest count in one byte. Write the pair and continue from `end`.

**Dry run:** on `"aaabcccc"`.

| start | end stops at | Pair written | Packed size |
|---|---|---|---|
| 0 | 3 | (3, a) | 2 |
| 3 | 4 | (1, b) | 4 |
| 4 | 8 | (4, c) | 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string rleEncode(const string& text) {
    string packed;
    int n = text.size();
    for (int start = 0, end = 0; start < n; start = end) {
        while (end < n && end - start < 255 && text[end] == text[start]) end++;
        packed += (char)(end - start);  // the count is a raw byte, not a digit
        packed += text[start];
    }
    return packed;
}

// packed must be the output of rleEncode.
string rleDecode(const string& packed) {
    string text;
    for (int i = 0; i + 1 < (int)packed.size(); i += 2) text.append((unsigned char)packed[i], packed[i + 1]);
    return text;
}

int main() {
    assert((rleEncode("aaabcccc") == string{3, 'a', 1, 'b', 4, 'c'}));
    assert(rleDecode(rleEncode("aaabcccc")) == "aaabcccc");
    assert(rleEncode("") == "" && rleDecode("") == "");
    assert(rleEncode("abcd").size() == 8);  // no runs: the size doubles

    string longRun(600, 'x');  // 255 + 255 + 90
    assert(rleEncode(longRun).size() == 6 && rleDecode(rleEncode(longRun)) == longRun);
    assert(rleDecode(rleEncode("111122")) == "111122");  // digits are ordinary data here

    mt19937 random(23);
    for (int test = 0; test < 500; test++) {
        string text;
        for (int run = random() % 8; run > 0; run--) text.append(random() % 400, (char)(random() % 3 * 127));
        assert(rleDecode(rleEncode(text)) == text);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time to encode, because `end` only moves forward. Decoding is O(n) in the size of the result. The output takes at most 2n bytes.

**Edge cases:** empty input; a run longer than 255; no runs at all.

**Follow-up:** "How do you avoid doubling bad data?" Use a control byte that means "repeat the next byte k times" or "copy the next k bytes". PackBits does this.

### P2. Huffman encode and decode (Classic, Medium)

**Problem:** Compress a byte string into one self-contained byte string, and decompress it. The decoder gets nothing else.

**Example:** `"AAAABBCD"` has counts A 4, B 2, C 1, D 1. The encoded text takes 14 bits, but the whole file takes 85 bits, which is 11 bytes.

**Pattern:** Greedy, Data compression

**How to recognize it:** Symbol counts are uneven, and you may choose any prefix code.

**Key idea:** Merge the two rarest nodes until one tree is left. Left means 0 and right means 1. [Classic greedy algorithms](../06-recursion-backtracking-greedy/07-greedy-classics.md) proves why this is optimal. What is new here is the **file**: it must carry the length and the tree.

**Dry run:** the merges are C1 + D1 = CD2, then B2 + CD2 = BCD4, then A4 + BCD4 = 8. Reading the paths from the root gives `A = 0`, `B = 10`, `C = 110`, `D = 111`.

The file has three parts. The tree is written in preorder (node, left, right): `0` for an inner node, `1` and 8 bits for a leaf.

| Part | Content | Bits |
|---|---|---|
| length | the number 8 | 32 |
| tree | `0 1A 0 1B 0 1C 1D` | 3 + 4 * 9 = 39 |
| body | `0 0 0 0 10 10 110 111` | 14 |

Here the header costs more than it saves. For 800 bytes of the same mix, the file is 184 bytes.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct BitWriter {  // see section 3
    string bytes;
    size_t used = 0;
    void put(uint32_t value, int width) {
        for (int i = width - 1; i >= 0; i--, used++) {
            if (used % 8 == 0) bytes += '\0';
            if ((value >> i) & 1u) bytes.back() |= (char)(0x80 >> (used % 8));
        }
    }
};

struct BitReader {
    const string& bytes;
    size_t used = 0;
    uint32_t get(int width) {
        uint32_t value = 0;
        for (int i = 0; i < width; i++, used++)
            value = (value << 1) | (((unsigned char)bytes.at(used / 8) >> (7 - used % 8)) & 1);
        return value;
    }
};

struct Node {
    int left = -1, right = -1;  // both -1 for a leaf
    unsigned char symbol = 0;
};

void writeTree(const vector<Node>& tree, int node, const string& path, BitWriter& out, vector<string>& code) {
    if (tree[node].left == -1) {
        out.put(1, 1);
        out.put(tree[node].symbol, 8);
        code[tree[node].symbol] = path;
        return;
    }
    out.put(0, 1);
    writeTree(tree, tree[node].left, path + '0', out, code);
    writeTree(tree, tree[node].right, path + '1', out, code);
}

int readTree(BitReader& in, vector<Node>& tree) {
    int node = tree.size();
    tree.push_back({});
    if (in.get(1) == 1) {
        tree[node].symbol = in.get(8);
        return node;
    }
    int left = readTree(in, tree);  // finish both calls first: they may move the vector
    int right = readTree(in, tree);
    tree[node].left = left;
    tree[node].right = right;
    return node;
}

// data must be shorter than 2^32 bytes.
string huffmanCompress(const string& data) {
    BitWriter out;
    out.put(data.size(), 32);
    if (data.empty()) return out.bytes;
    array<long long, 256> count{};
    for (unsigned char c : data) count[c]++;

    vector<Node> tree;
    using Item = pair<long long, int>;  // {count, node}
    priority_queue<Item, vector<Item>, greater<Item>> waiting;
    for (int s = 0; s < 256; s++) {
        if (count[s] == 0) continue;
        waiting.push({count[s], (int)tree.size()});
        tree.push_back({-1, -1, (unsigned char)s});
    }
    while (waiting.size() > 1) {
        Item first = waiting.top();
        waiting.pop();
        Item second = waiting.top();
        waiting.pop();
        waiting.push({first.first + second.first, (int)tree.size()});
        tree.push_back({first.second, second.second, 0});
    }
    vector<string> code(256);
    writeTree(tree, waiting.top().second, "", out, code);
    for (unsigned char c : data)
        for (char bit : code[c]) out.put(bit == '1', 1);
    return out.bytes;
}

// packed must be the output of huffmanCompress.
string huffmanDecompress(const string& packed) {
    BitReader in{packed};
    uint32_t length = in.get(32);
    string data;
    if (length == 0) return data;
    vector<Node> tree;
    int root = readTree(in, tree);
    while (data.size() < length) {  // stop by count, so padding is never decoded
        int node = root;
        while (tree[node].left != -1) node = in.get(1) ? tree[node].right : tree[node].left;
        data += (char)tree[node].symbol;
    }
    return data;
}

int main() {
    BitWriter writer;  // the sequence from section 3
    writer.put(5, 3);
    writer.put(1, 1);
    writer.put(3, 6);
    assert(writer.bytes == "\xB0\xC0");  // 10110000 11000000
    BitReader reader{writer.bytes};
    assert(reader.get(3) == 5 && reader.get(1) == 1 && reader.get(6) == 3);

    auto roundTrip = [](const string& data) { return huffmanDecompress(huffmanCompress(data)) == data; };
    assert(huffmanCompress("AAAABBCD").size() == 11 && roundTrip("AAAABBCD"));

    string big;
    for (int i = 0; i < 100; i++) big += "AAAABBCD";  // 32 + 39 + 1400 bits
    assert(huffmanCompress(big).size() == 184 && roundTrip(big));

    assert(huffmanCompress("").size() == 4 && roundTrip(""));
    // One symbol: the tree is a single leaf and each code is empty. The length says how many.
    assert(huffmanCompress(string(1000, 'z')).size() == 6 && roundTrip(string(1000, 'z')));

    string all;
    for (int s = 0; s < 256; s++) all += (char)s;
    assert(huffmanCompress(all).size() == 580 && roundTrip(all));  // 32 + 2559 + 2048 bits

    mt19937 random(29);
    for (int test = 0; test < 300; test++) {
        string data(random() % 200, '\0');
        int alphabet = test % 2 ? 256 : 1 + random() % 5;
        for (char& c : data) c = (char)(random() % alphabet);
        assert(roundTrip(data));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** for `n` bytes and `s <= 256` different symbols, O(n + s^2 + B) time, where `B` is the number of body bits. The `s^2` is for the code strings of a chain-shaped tree. Space is O(n + s^2), including the O(s) recursion stack.

**Follow-up:** "How do you make the header smaller?" Store only the code lengths and use canonical codes (section 6). "What if the data does not fit in memory?" Compress block by block, each with its own header.

### P3. LZW encode and decode (Classic, Medium)

**Problem:** Replace a byte string by a list of dictionary codes. The dictionary starts with the 256 single bytes and grows in the same way on both sides. Then decode the list.

**Example:** `"ABABABA"` becomes `65, 66, 256, 258`, where 65 is `A` and 66 is `B`. Four codes stand for seven bytes.

**Pattern:** Data compression, Hash map lookup

**How to recognize it:** Pieces repeat, you want one pass, and no dictionary may be sent.

**Key idea:** Keep extending the current word `w` while `w + c` is in the dictionary. When it is not, output the code of `w`, add `w + c` as a new code, and restart from `c`. Store a word as (code of `w`, next byte), so that one lookup does not copy strings.

**Dry run:** encoding `"ABABABA"`.

| Read | w before | Is w + c known? | Output | New entry | w after |
|---|---|---|---|---|---|
| A | (empty) | yes | | | A |
| B | A | no | 65 | 256 = AB | B |
| A | B | no | 66 | 257 = BA | A |
| B | A | yes, AB | | | AB |
| A | AB | no | 256 | 258 = ABA | A |
| B | A | yes, AB | | | AB |
| A | AB | yes, ABA | | | ABA |
| end | ABA | | 258 | | |

The decoder adds each entry **one step later**, because it needs the first byte of the next word.

| Code | Known? | Word | New entry |
|---|---|---|---|
| 65 | yes | A | none yet |
| 66 | yes | B | 256 = A + B |
| 256 | yes | AB | 257 = B + A |
| 258 | **no**, 258 is the next free code | AB + A = ABA | 258 = ABA |

An unknown code can only be the entry the encoder made one step ago: the previous word plus the first byte of the current word. But the current word **is** that entry. So it starts with `previous[0]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Both sides need the same maxCodes, from 256 to 1000000. A full dictionary stops growing.
vector<int> lzwEncode(const string& data, int maxCodes = 4096) {
    unordered_map<int, int> longer;  // code of w * 256 + c -> code of w + c
    int nextCode = 256, current = -1;  // current = code of w, -1 while w is empty
    vector<int> codes;
    for (unsigned char c : data) {
        if (current == -1) {
            current = c;
            continue;
        }
        int key = current * 256 + c;
        auto found = longer.find(key);
        if (found != longer.end()) {
            current = found->second;
            continue;
        }
        codes.push_back(current);
        if (nextCode < maxCodes) longer[key] = nextCode++;
        current = c;
    }
    if (current != -1) codes.push_back(current);  // do not forget the last word
    return codes;
}

string lzwDecode(const vector<int>& codes, int maxCodes = 4096) {
    vector<string> words;
    for (int c = 0; c < 256; c++) words.push_back(string(1, (char)c));
    string data, previous;
    for (int code : codes) {
        string word;
        if (code < (int)words.size()) {
            word = words[code];
        } else {
            assert(code == (int)words.size() && !previous.empty());  // anything else is bad input
            word = previous + previous[0];
        }
        if (!previous.empty() && (int)words.size() < maxCodes) words.push_back(previous + word[0]);
        data += word;
        previous = word;
    }
    return data;
}

int main() {
    assert((lzwEncode("ABABABA") == vector<int>{65, 66, 256, 258}));
    assert(lzwDecode({65, 66, 256, 258}) == "ABABABA");
    assert(lzwEncode("").empty() && lzwDecode({}) == "");
    // Every code after the first is one the decoder has not made yet.
    assert((lzwEncode("aaaaaa") == vector<int>{97, 256, 257}) && lzwDecode({97, 256, 257}) == "aaaaaa");
    // Room for only one new entry.
    assert((lzwEncode("ABABABA", 257) == vector<int>{65, 66, 256, 256, 65}));
    assert(lzwDecode({65, 66, 256, 256, 65}, 257) == "ABABABA");

    mt19937 random(31);
    for (int test = 0; test < 600; test++) {
        string data(random() % 300, '\0');
        for (char& c : data) c = (char)(random() % (test % 3 ? 3 : 256));
        int maxCodes = test % 2 ? 4096 : 256 + random() % 20;
        assert(lzwDecode(lzwEncode(data, maxCodes), maxCodes) == data);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** encoding is O(n) time on average, with one hash lookup per byte, and O(M) extra space for `M = maxCodes`. Decoding is O(n + M) time and space: each new word is at most one byte longer than a word already written.

**Follow-up:** "How many bits per code?" With 4096 codes, 12 bits, so the example takes 48 bits instead of 56. GIF starts with shorter codes and widens them.

### P4. Burrows-Wheeler transform (Classic, Hard)

**Problem:** Add an end marker `$` to a text. A **rotation** moves some characters from the front to the back. Sort all rotations of the result and return the last column. Then rebuild the text from that column alone. Every character of the text must be larger than `$` in ASCII (letters and digits are, the space is not).

**Example:** `"banana"` becomes `"annb$aa"`. Equal letters have moved next to each other.

**Pattern:** Data compression, Suffix array

**How to recognize it:** "Sorted rotations", "last column", and a rebuild from that column alone, so the rearrangement must be reversible.

**Brute force:** Build all `n` rotations as strings and sort them: O(n^2) space and O(n^2 log n) time.

**Key idea:** Look at the sorted rows:

| Row | Sorted rotation (first column ... last column) | Last |
|---|---|---|
| 0 | `$banana` | a |
| 1 | `a$banan` | n |
| 2 | `ana$ban` | n |
| 3 | `anana$b` | b |
| 4 | `banana$` | $ |
| 5 | `na$bana` | a |
| 6 | `nana$ba` | a |

The first column is just the last column sorted: `$aaabnn`. In every row, the last character stands **just before** the first one in the text.

It is reversible because **the k-th `a` in the last column and the k-th `a` in the first column are the same `a`.** Move that `a` to the front in every row that ends with it. These rows now start with `a`, so the rest decides their order, as it did before. Their order stays.

**Dry run (inverse):** `jump[row]` is the row that **starts** with the character that this row **ends** with.

| row | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| last[row] | a | n | n | b | $ | a | a |
| which copy | 1st a | 1st n | 2nd n | 1st b | 1st $ | 2nd a | 3rd a |
| jump[row] | 1 | 5 | 6 | 4 | 0 | 2 | 3 |

Row 0 starts with `$`, so its last character is the last letter of the text. Follow the jumps: rows 0, 1, 5, 2, 6, 3 give `a n a n a b`. Row 4 gives `$`, so stop. Reversed, this is `banana`.

To sort rotations fast, use prefix doubling, as in [suffix arrays](06-suffix-arrays-and-lcp.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const char END = '$';

// Start positions of the rotations of s, in sorted order. All rotations must differ.
vector<int> sortRotations(const string& s) {
    int n = s.size();
    vector<int> order(n), group(n), fresh(n);
    iota(order.begin(), order.end(), 0);
    for (int i = 0; i < n; i++) group[i] = (unsigned char)s[i];
    for (int half = 1;; half *= 2) {
        auto key = [&](int i) { return make_pair(group[i], group[(i + half) % n]); };
        sort(order.begin(), order.end(), [&](int a, int b) { return key(a) < key(b); });
        fresh[order[0]] = 0;
        for (int i = 1; i < n; i++) fresh[order[i]] = fresh[order[i - 1]] + (key(order[i - 1]) < key(order[i]));
        group = fresh;
        if (group[order[n - 1]] == n - 1) return order;  // every rotation has its own group
    }
}

string bwt(const string& text) {
    for (unsigned char c : text) assert(c > END);
    string s = text + END;
    int n = s.size();
    string last;
    for (int start : sortRotations(s)) last += s[(start + n - 1) % n];
    return last;
}

// last must be the output of bwt.
string inverseBwt(const string& last) {
    array<int, 256> count{}, firstRow{}, seen{};
    for (unsigned char c : last) count[c]++;
    for (int c = 1; c < 256; c++) firstRow[c] = firstRow[c - 1] + count[c - 1];
    vector<int> jump;
    for (unsigned char c : last) jump.push_back(firstRow[c] + seen[c]++);
    string text;
    for (int row = 0; last[row] != END; row = jump[row]) text += last[row];
    reverse(text.begin(), text.end());
    return text;
}

string slowBwt(const string& text) {  // the model: build every rotation
    string s = text + END;
    vector<string> rows;
    for (size_t i = 0; i < s.size(); i++) rows.push_back(s.substr(i) + s.substr(0, i));
    sort(rows.begin(), rows.end());
    string last;
    for (const string& row : rows) last += row.back();
    return last;
}

int main() {
    assert(bwt("banana") == "annb$aa" && inverseBwt("annb$aa") == "banana");
    assert(bwt("") == "$" && inverseBwt("$") == "");
    assert(bwt("ababab") == "bbb$aaa" && inverseBwt("bbb$aaa") == "ababab");  // periodic text
    assert(bwt("aaaa") == "aaaa$");

    mt19937 random(37);
    for (int test = 0; test < 500; test++) {
        string text(random() % 60, 'a');
        for (char& c : text) c += random() % 3;
        assert(bwt(text) == slowBwt(text));
        assert(inverseBwt(bwt(text)) == text);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** forward, O(n log^2 n) time, because there are O(log n) doubling rounds and each one sorts in O(n log n). Inverse, O(n) time plus 256 steps for the table. Both use O(n) space.

**Follow-up:** "What if the data can contain any byte?" Treat the end marker as an extra symbol with value -1, outside the byte range.

## Common pitfalls

1. **Digit counts on text with digits.** If `111` is written as `31`, the decoder cannot tell count from data. Use fixed-width counts.
2. **A count that does not fit.** A run of 300 in one byte becomes 44. Split long runs.
3. **Decoding the padding.** The unused bits of the last byte look like codes. Store the length, or add an end symbol.
4. **Huffman with one symbol.** Its tree path is empty. That works only if the format stores the length. Otherwise give it a 1-bit code.
5. **Using `char` as an index.** `count[c]` fails when `char` is signed and `c` is above 127. Convert to `unsigned char`.
6. **LZW decoder without the unknown-code case.** It passes simple tests and then crashes on `"aaa"`.
7. **LZ77 copy with `substr`.** When `length > offset`, the characters do not exist yet. Copy one at a time.

## Practice list

- [ ] [Decompress Run-Length Encoded List](https://leetcode.com/problems/decompress-run-length-encoded-list/) (LeetCode 1313, Easy): read the array in pairs.
- [ ] [String Compression](https://leetcode.com/problems/string-compression/) (LeetCode 443, Medium): a read index and a write index.
- [ ] [UTF-8 Validation](https://leetcode.com/problems/utf-8-validation/) (LeetCode 393, Medium): the first byte of a symbol tells how many bytes follow.
- [ ] [RLE Iterator](https://leetcode.com/problems/rle-iterator/) (LeetCode 900, Medium): skip whole runs without expanding them.
- [ ] [Decode String](https://leetcode.com/problems/decode-string/) (LeetCode 394, Medium): a stack for the nested counts.
- [ ] [Minimum Cost to Connect Sticks](https://leetcode.com/problems/minimum-cost-to-connect-sticks/) (LeetCode 1167, Medium, Premium): the Huffman merge without the codes.
- [ ] [String Compression II](https://leetcode.com/problems/string-compression-ii/) (LeetCode 1531, Hard): DP over the position and the number of deletions.

## Interview questions

<details>
<summary><strong>Q1. Can a lossless compressor make every file smaller?</strong></summary>

No. There are 2^n files of n bits but only 2^n - 1 shorter ones, so two files would have to share an output. A good compressor shrinks the files people really have. It grows some others, by very little if it can store a block unchanged.

</details>

<details>
<summary><strong>Q2. How good is Huffman coding?</strong></summary>

It is optimal among prefix codes with one code per symbol. With at least two symbols, its average length is at least the entropy and less than the entropy plus 1. It wastes space when one symbol is very likely, because it cannot spend less than 1 bit. Arithmetic coding handles that case.

</details>

<details>
<summary><strong>Q3. Compare LZ77 and LZW.</strong></summary>

LZ77 points back into recent text with an offset and a length. LZW sends only numbers from a dictionary that both sides build. DEFLATE, used in gzip, zip and PNG, combines LZ77 with Huffman coding. GIF uses LZW.

</details>

<details>
<summary><strong>Q4. How do you test a compressor?</strong></summary>

I check that decode(encode(x)) equals x on edge cases and many random inputs. I also check a few exact outputs or sizes, because copying the input would pass a round trip. A decoder for untrusted data also needs damaged-input tests and an output size limit.

</details>
