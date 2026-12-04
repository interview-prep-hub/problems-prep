# Stacks for Expressions and Parentheses

> **Level:** Intermediate · **Priority:** T1 · **Time:** 330 min · **Read first:** [Stack from zero](05-stack-from-zero.md) · **Next:** [Queue from zero](07-queue-from-zero.md)

This chapter teaches how a program reads arithmetic expressions and nested brackets. Calculator and parentheses questions are common in interviews, and a few ideas solve almost all of them.

## Quick revision

- **Infix** puts the operator between its operands (`a+b`), **prefix** puts it before (`+ab`), **postfix** puts it after (`ab+`). Operands keep the same order in all three.
- Prefix and postfix need no parentheses and no precedence rules, if every operator takes a fixed number of operands.
- **Evaluate postfix:** scan left to right. Push numbers. On an operator, the first pop is the **right** operand.
- **Evaluate prefix:** scan right to left. The first pop is the **left** operand.
- **Precedence:** `^`, then `*` and `/`, then `+` and `-`. `^` groups from the right. The other four group from the left.
- **Infix to postfix (shunting yard):** operands go to the output. A new operator first pops stronger operators, and equal ones if it groups from the left.
- **Infix to prefix:** reverse, swap `(` with `)`, convert with the equal-precedence rule flipped, reverse again.
- **`+ -` with parentheses:** a running total and a sign. On `(`, save both. On `)`, restore them.
- **`+ - * /` without parentheses:** keep `total` and `lastTerm`. `*` and `/` change only `lastTerm`.
- **All of it together:** one stack for values and one for operators, or recursive descent (one function for each grammar rule).
- **One bracket type:** a counter is enough. It must never go below 0, and it must end at 0.
- **Need positions or lengths:** push indexes, not characters.
- **Wildcards:** keep the lowest and highest possible open count.
- **O(1) space for the longest valid substring:** count from the left, then from the right.

## How to recognize it

Ask these four questions. If the answers are yes, you are in this chapter.

1. Is the input a string or a list of tokens that has **operators** or **brackets**? (A **token** is one unit, such as a number or a `+`.)
2. Must an **inner** part be finished before the outer part, because of brackets or because one operator binds first?
3. Must some item **wait** for later items before you can finish it?
4. Is the **most recent** waiting item always finished first?

Then pick the tool:

```mermaid
flowchart TD
    A["What does the problem ask?"] --> B["Brackets only"]
    A --> C["Compute or convert an expression"]
    A --> D["Nested text with its own rules"]
    B --> B1["One type, a yes/no or a count: counter"]
    B --> B2["Several types: stack of characters"]
    B --> B3["Which positions, or how long: stack of indexes"]
    B --> B4["Wildcard characters: range of open counts"]
    C --> C1["Postfix or prefix: one value stack"]
    C --> C2["Infix, only + and -: total and sign"]
    C --> C3["Infix, no parentheses: total and last term"]
    C --> C4["Infix, everything: two stacks or recursive descent"]
    D --> D1["Stack of saved states, or recursive descent"]
```

| Words in the problem | What they tell you |
|---|---|
| "valid", "balanced", "well-formed" parentheses | Counter, or a stack when there are several types |
| "minimum number of insertions to make it valid" | Count unmatched openers and unmatched closers |
| "remove the minimum number of parentheses" | Stack of indexes: delete exactly the unmatched ones |
| "longest valid parentheses substring" | Stack of indexes, or two counting passes |
| "`*` can be `(`, `)` or empty" | Track a range of open counts |
| "score of `AB` is A + B, score of `(A)` is 2 * A" | The definition is recursive: one stack level for each depth |
| "Reverse Polish Notation", "postfix" | Value stack, left to right |
| "evaluate the expression", "basic calculator", "do not use eval" | Look at which operators and brackets are allowed, then pick from the chart |
| "division truncates toward zero" | A calculator. C++ `/` on integers already does this |
| "formula", "a group followed by a count" | Save the state on `(`, combine and multiply on `)` |
| "groups right-to-left", nested `? :` | Process from the right |
| "defined by the following rules" (a grammar) | Recursive descent |
| "convert infix to postfix" | Shunting yard |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "generate all valid parentheses strings" | [Backtracking](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md) | You build every string. There is nothing to read. |
| "all results from every way to add parentheses" | [Divide and conquer](../06-recursion-backtracking-greedy/05-divide-and-conquer.md) | You choose the grouping, so you try each operator as the last one. |
| "the best value over all ways to bracket" | [Interval DP](../09-dynamic-programming/09-interval-dp.md) | Best over many groupings. One scan sees only one grouping. |
| "add operators between digits to reach a target" | [Backtracking search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | The expression is the unknown. |
| "return **all** results of removing the fewest parentheses" | [Backtracking search](../06-recursion-backtracking-greedy/04-backtracking-constraint-search.md) | One scan gives one answer. All answers need a search. |
| "longest valid parentheses **subsequence**" | A counter | You may skip characters, so the answer is twice the number of matched pairs. |
| "next greater", "previous smaller" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | The stack stays sorted by value. There is no nesting in the input. |
| Fixed fields, such as a date or an IP address | [String parsing](../02-arrays-strings-hashing/07-string-parsing-and-log-processing.md) | Nothing nests, so nothing has to wait on a stack. |

## 1. The idea in plain English

Think of reading `2 * (3 + 4)` aloud. You see `2 *`, but you cannot multiply yet, because the right side is not finished. So you remember "2, times" and work inside the brackets. When they close, you come back to what you remembered.

```text
read 2 *      remember: "2 *"
read (        start a new inner problem
read 3 + 4    inner result is 7
read )        come back: 2 * 7 = 14
```

With more brackets you remember more things, and you come back to the newest one first. That is a stack.

## 2. Infix, prefix and postfix

An **operator** is a symbol such as `+`. An **operand** is a value it works on. A **binary** operator takes two operands. A **unary** operator takes one, such as the minus in `-5`.

An expression is really a tree. The three notations are three ways to write the same tree.

```text
        *          prefix  (operator before its parts):  * + a b c
       / \         infix   (operator between):           (a + b) * c
      +   c        postfix (operator after its parts):   a b + c *
     / \
    a   b
```

(These are the three depth-first orders from [tree traversals](../07-trees/02-tree-traversals.md).)

### Converting by hand

1. Add parentheses around **every** operation, following precedence and associativity (section 3).
2. For postfix, move each operator to the place of its own closing parenthesis. For prefix, move it to its opening parenthesis.
3. Erase all parentheses.

```text
infix                 a + b * c - d
fully parenthesized   ((a + (b * c)) - d)
postfix               a b c * + d -
prefix                - + a * b c d
```

| Infix | Postfix | Prefix |
|---|---|---|
| `a + b` | `a b +` | `+ a b` |
| `a + b * c` | `a b c * +` | `+ a * b c` |
| `(a + b) * c` | `a b + c *` | `* + a b c` |
| `a - b - c` | `a b - c -` | `- - a b c` |
| `a ^ b ^ c` | `a b c ^ ^` | `^ a ^ b c` |
| `(a + b) * (c - d)` | `a b + c d - *` | `* + a b - c d` |

Prefix is **not** postfix read backwards. For `a - b`, postfix backwards is `- b a`, but prefix is `- a b`.

Computers like postfix because one left-to-right pass can evaluate it. When an operator arrives, its two operands are already finished.

## 3. Precedence, associativity and signs

**Precedence** says which operator binds first. In `2 + 3 * 4`, `*` has higher precedence, so the value is 14.

**Associativity** says how to group operators of **equal** precedence.

| Operators | Precedence | Associativity | Example |
|---|---|---|---|
| `^` (power) | highest | right | `2^3^2 = 2^(3^2) = 512` |
| `*` `/` | middle | left | `8/4*2 = (8/4)*2 = 4` |
| `+` `-` | lowest | left | `8-4-2 = (8-4)-2 = 2` |

In C++, `^` means bitwise XOR, not power. In this chapter it means power only inside the expressions we read.

**Signs.** A `-` is **unary** when it is at the start, after `(`, or after another operator. In all other places it is binary. Three ways to handle a unary minus:

| Way | How | Limit |
|---|---|---|
| Keep a `sign` variable | Multiply the next number or group by -1 | Natural when there are only `+` and `-` |
| Insert a 0 | Read `-x` as `0-x` at the start or after `(` | Wrong after `*` or `/`: `2*-3` would become `2*0-3` |
| A grammar rule | `factor = '-' factor` | Needs recursive descent, handles `2*-3` and `--3` |

**Division.** C++ integer division truncates toward zero: `-7 / 2` is `-3`, not `-4`.

## 4. The parentheses toolbox

A string of `(` and `)` is **valid** when it is empty, or two valid strings joined, or a valid string inside `( )`.

**Tool 1: a depth counter.** Add 1 for `(` and subtract 1 for `)`. This number is the **balance**, also called the depth. The string is valid exactly when the balance never goes below 0 and ends at 0.

Why "exactly": every string built by the rules above has this property. In the other direction, take a non-empty string with the property. Cut it where the balance first returns to 0. It now reads `(A)B`, and `A` and `B` have the property too. So the rules can build it.

```text
s          (   (   )   )   )   (
balance    1   2   1   0  -1   0      invalid: it went below 0, although it ends at 0
```

**Tool 2: a stack of characters.** With several types, counts are not enough: `([)]` has correct counts and a wrong order. Push each opener. A closer must match the top opener, which you then pop. At the end the stack must be empty. See [Valid Parentheses](05-stack-from-zero.md).

**Tool 3: a stack of indexes.** A counter says how many brackets are open. A stack of indexes also says **which** ones, so you can delete them or measure a length.

```text
s = ( ( ) (        after the scan, the stack holds indexes 0 and 3:
    0 1 2 3        those two openers have no partner
```

**Tool 4: two-pass counting.** Scan left to right to catch extra `)`. Scan right to left to catch extra `(`. It uses only counters, so it needs O(1) space. [P19](#p19-longest-valid-parentheses-leetcode-32-hard) shows it.

## 5. Calculators: choose by the operators

| The expression has | What must wait | Method | Problem |
|---|---|---|---|
| `+ -` and `( )` | The total and sign outside each bracket | Total, sign, stack of saved pairs | [P16](#p16-basic-calculator-leetcode-224-hard) |
| `+ - * /` | Only the last term, because `*` may follow | `total` and `lastTerm` | [P13](#p13-basic-calculator-ii-leetcode-227-medium) |
| `+ - * /` and `( )` | Any number of values and operators | Two stacks | [P17](#p17-basic-calculator-iii-leetcode-772-hard-premium) |
| Anything, including new rules | Whatever the grammar says | Recursive descent | Section 6 |

A **term** is a piece joined by `*` and `/`. In `7 - 2*3 + 4`, the terms are `7`, `-2*3` and `4`. The value is the sum of the terms.

## 6. Recursive descent parsing

A **grammar** is a list of rules that says how an expression is built. **Recursive descent** turns each rule into one function. The functions call each other in the same shape as the rules.

```text
expr    = term    (('+' | '-') term)*
term    = factor  (('*' | '/') factor)*
factor  = '-' factor  |  power
power   = primary ('^' factor)?
primary = number  |  '(' expr ')'
```

Here `|` means "or", `*` after a group means "zero or more times", and `?` means "zero or one time". Quoted symbols appear in the input.

- **Precedence** comes from the layers. `expr` adds terms, and each term is finished before it is added. So `*` binds tighter than `+`.
- **Left associativity** comes from a loop. `expr` takes terms one by one and applies each at once: `(8 - 4) - 2`.
- **Right associativity** comes from recursion on the right side. `power` asks `factor` for the whole exponent, including any further `^`.
- **Brackets** come from `primary` calling `expr` again.

Do not write the rule as `expr = expr '-' term`. The function `expr` would call itself first, without reading anything, and never stop.

The calls for `2 + 3 * 4`:

```text
expr
 +-- term -> ... -> 2
 +-- sees '+'
 +-- term
      +-- factor -> ... -> 3
      +-- sees '*'
      +-- factor -> ... -> 4        term returns 12
 expr returns 2 + 12 = 14
```

This calculator assumes a valid expression, non-negative whole numbers, no division by zero, a small non-negative exponent, results that fit in `long long`, and nesting that is not deep enough to overflow the call stack.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Calculator {
    string text;
    size_t pos = 0;

    // Returns the next non-space character without using it, or '\0' at the end.
    char peek() {
        while (pos < text.size() && text[pos] == ' ') pos++;
        return pos < text.size() ? text[pos] : '\0';
    }
    long long expr() {
        long long value = term();
        while (peek() == '+' || peek() == '-') {  // a loop gives left associativity
            char op = text[pos++];
            long long right = term();
            value = op == '+' ? value + right : value - right;
        }
        return value;
    }
    long long term() {
        long long value = factor();
        while (peek() == '*' || peek() == '/') {
            char op = text[pos++];
            long long right = factor();
            value = op == '*' ? value * right : value / right;
        }
        return value;
    }
    long long factor() {
        if (peek() == '-') {
            pos++;
            return -factor();
        }
        return power();
    }
    long long power() {
        long long base = primary();
        if (peek() != '^') return base;
        pos++;
        long long exponent = factor();  // recursion on the right gives right associativity
        long long result = 1;
        for (long long i = 0; i < exponent; i++) result *= base;
        return result;
    }
    long long primary() {
        if (peek() == '(') {
            pos++;
            long long value = expr();
            peek();  // skip spaces before ')'
            pos++;   // use the ')'
            return value;
        }
        long long number = 0;
        while (pos < text.size() && isdigit((unsigned char)text[pos])) {
            number = number * 10 + (text[pos++] - '0');
        }
        return number;
    }

public:
    long long evaluate(const string& input) {
        text = input;
        pos = 0;
        return expr();
    }
};

int main() {
    Calculator calc;
    assert(calc.evaluate("2 + 3 * 4") == 14);
    assert(calc.evaluate("8 - 4 - 2") == 2);          // left to right
    assert(calc.evaluate("2 ^ 3 ^ 2") == 512);        // right to left
    assert(calc.evaluate("-2 ^ 2") == -4);            // this grammar reads it as -(2^2)
    assert(calc.evaluate("(-2) ^ 2") == 4);
    assert(calc.evaluate("2 * -3") == -6);            // unary minus after an operator
    assert(calc.evaluate("( 1 + 2 ) * (10 / 4)") == 6);
    assert(calc.evaluate("-7 / 2") == -3);            // truncates toward zero
    assert(calc.evaluate("42") == 42);
    cout << "All tests passed\n";
}
```

Each character is read once, so the time is O(n) plus the multiplications of each power. The space is the recursion depth, O(n) in the worst case.

To add a new operator level, you add one function between two existing ones. That is why this method is the best choice when the rules are unusual or may grow.

## 7. Solved problems

In P1 to P6, P11 and P12, the input is a valid expression with no spaces. Each operand is one letter or digit. Operators are binary.

### P1. Evaluate a postfix expression (Classic, Easy)

**Problem:** Find the value of a postfix expression with single-digit operands and the operators `+ - * /`. No division by zero happens, and all values fit in `long long`.

**Example:** `"231*+9-"` gives `-4`, because it means `2 + 3*1 - 9`.

**Pattern:** Stack simulation

**How to recognize it:** Each operator comes **after** its operands, so it uses the two newest unfinished values.

**Brute force:** Find the first operator, replace it and the two values before it with the result, and repeat. Each replacement shifts the rest, so it is O(n^2).

**Key idea:** Keep a stack of values. An operator pops two and pushes one result. The first pop is the **right** operand.

**Dry run:**

| Read | Action | Stack (top on the right) |
|---|---|---|
| `2` `3` `1` | push each | `2 3 1` |
| `*` | 3 * 1 | `2 3` |
| `+` | 2 + 3 | `5` |
| `9` | push | `5 9` |
| `-` | 5 - 9 | `-4` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long evaluatePostfix(const string& expression) {
    vector<long long> values;
    for (char c : expression) {
        if (isdigit((unsigned char)c)) {
            values.push_back(c - '0');
            continue;
        }
        long long right = values.back();  // pushed last, so it is the right operand
        values.pop_back();
        long long& left = values.back();
        if (c == '+') left += right;
        else if (c == '-') left -= right;
        else if (c == '*') left *= right;
        else left /= right;
    }
    return values.back();
}

int main() {
    assert(evaluatePostfix("231*+9-") == -4);
    assert(evaluatePostfix("7") == 7);       // one operand, no operator
    assert(evaluatePostfix("93/") == 3);     // 9 / 3, not 3 / 9
    assert(evaluatePostfix("82-4-") == 2);   // (8 - 2) - 4
    assert(evaluatePostfix("05-2/") == -2);  // -5 / 2 truncates toward zero
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one push for each operand and constant work for each operator. O(n) space for the stack.

### P2. Evaluate a prefix expression (Classic, Easy)

**Problem:** Find the value of a prefix expression, with the same limits as P1.

**Example:** `"-9*23"` gives `3`, because it means `9 - 2*3`.

**Pattern:** Stack simulation

**How to recognize it:** Each operator comes **before** its operands. Read backwards, and the operands arrive first again.

**Key idea:** Scan from **right to left**. Now the first pop is the **left** operand, because it was read last.

**Dry run:**

| Read (right to left) | Action | Stack (top on the right) |
|---|---|---|
| `3` `2` | push each | `3 2` |
| `*` | 2 * 3 | `6` |
| `9` | push | `6 9` |
| `-` | 9 - 6 | `3` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long evaluatePrefix(const string& expression) {
    vector<long long> values;
    for (int i = (int)expression.size() - 1; i >= 0; i--) {
        char c = expression[i];
        if (isdigit((unsigned char)c)) {
            values.push_back(c - '0');
            continue;
        }
        long long left = values.back();  // read last, so it is the left operand
        values.pop_back();
        long long& top = values.back();  // the right operand, replaced by the result
        if (c == '+') top = left + top;
        else if (c == '-') top = left - top;
        else if (c == '*') top = left * top;
        else top = left / top;
    }
    return values.back();
}

int main() {
    assert(evaluatePrefix("-9*23") == 3);
    assert(evaluatePrefix("5") == 5);
    assert(evaluatePrefix("-+7*45+20") == 25);  // (7 + 4*5) - (2 + 0)
    assert(evaluatePrefix("/93") == 3);         // order matters
    assert(evaluatePrefix("--824") == 2);       // (8 - 2) - 4
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for one backward pass. O(n) space for the stack.

### P3. Postfix to infix (Classic, Easy)

**Problem:** Rewrite a postfix expression as a fully parenthesized infix expression.

**Example:** `"ab+c*"` gives `"((a+b)*c)"`.

**Pattern:** Expression parsing

**How to recognize it:** It is P1, but you build text instead of numbers.

**Key idea:** The stack holds finished sub-expressions as strings. On an operator, pop `right`, then `left`, and push `(left op right)`. The same stack move solves P3 to P6. Only the reading direction and the joining order change.

| Conversion | Read | First pop | Push |
|---|---|---|---|
| Postfix to infix (P3) | left to right | right operand | `(L op R)` |
| Prefix to infix (P4) | right to left | left operand | `(L op R)` |
| Postfix to prefix (P5) | left to right | right operand | `op L R` |
| Prefix to postfix (P6) | right to left | left operand | `L R op` |

**Dry run:** on `"ab+c*"`.

| Read | Stack of strings (top on the right) |
|---|---|
| `a` `b` | `a` `b` |
| `+` | `(a+b)` |
| `c` | `(a+b)` `c` |
| `*` | `((a+b)*c)` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string postfixToInfix(const string& expression) {
    vector<string> parts;
    for (char c : expression) {
        if (isalnum((unsigned char)c)) {
            parts.push_back(string(1, c));
            continue;
        }
        string right = parts.back();
        parts.pop_back();
        parts.back() = "(" + parts.back() + c + right + ")";
    }
    return parts.back();
}

int main() {
    assert(postfixToInfix("ab+c*") == "((a+b)*c)");
    assert(postfixToInfix("a") == "a");
    assert(postfixToInfix("ab-c-") == "((a-b)-c)");
    assert(postfixToInfix("abc--") == "(a-(b-c))");  // same letters, other tree
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time in the worst case, because a long chain copies a growing string at each operator. O(n) space: each input character is in only one string on the stack.

**Follow-up:** "Print as few parentheses as possible." Store each part's precedence. Wrap a child that is weaker than its parent, or equal to it on the side where associativity would regroup it.

### P4. Prefix to infix (Classic, Easy)

**Problem:** Rewrite a prefix expression as a fully parenthesized infix expression.

**Example:** `"*+abc"` gives `"((a+b)*c)"`.

**Pattern:** Expression parsing

**How to recognize it:** Operators come first, so you read from the right, as in P2.

**Key idea:** Scan backwards. The first pop is the **left** part.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string prefixToInfix(const string& expression) {
    vector<string> parts;
    for (int i = (int)expression.size() - 1; i >= 0; i--) {
        char c = expression[i];
        if (isalnum((unsigned char)c)) {
            parts.push_back(string(1, c));
            continue;
        }
        string left = parts.back();
        parts.pop_back();
        parts.back() = "(" + left + c + parts.back() + ")";
    }
    return parts.back();
}

int main() {
    assert(prefixToInfix("*+abc") == "((a+b)*c)");
    assert(prefixToInfix("z") == "z");
    assert(prefixToInfix("--abc") == "((a-b)-c)");
    assert(prefixToInfix("-a-bc") == "(a-(b-c))");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) worst case time from string copies, and O(n) space.

### P5. Postfix to prefix (Classic, Easy)

**Problem:** Rewrite a postfix expression in prefix form.

**Example:** `"ab+cd-*"` gives `"*+ab-cd"`.

**Pattern:** Expression parsing

**How to recognize it:** The input is postfix and the output is another notation, not a value. Each operator comes after its two parts, so both are ready on the stack.

**Key idea:** Rebuild each subtree bottom-up as `op + left + right`. No parentheses are needed.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string postfixToPrefix(const string& expression) {
    vector<string> parts;
    for (char c : expression) {
        if (isalnum((unsigned char)c)) {
            parts.push_back(string(1, c));
            continue;
        }
        string right = parts.back();
        parts.pop_back();
        parts.back() = c + parts.back() + right;  // operator, left, right
    }
    return parts.back();
}

int main() {
    assert(postfixToPrefix("ab+cd-*") == "*+ab-cd");
    assert(postfixToPrefix("a") == "a");
    assert(postfixToPrefix("ab-c-") == "--abc");
    assert(postfixToPrefix("abc^^") == "^a^bc");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) worst case time from string copies, and O(n) space.

**Follow-up:** "Do it in O(n)." Build the expression tree with a stack of node pointers, then print it in preorder.

### P6. Prefix to postfix (Classic, Easy)

**Problem:** Rewrite a prefix expression in postfix form.

**Example:** `"*+ab-cd"` gives `"ab+cd-*"`.

**Pattern:** Expression parsing

**How to recognize it:** The output is another notation, not a value. The input has each operator first, so read it from the right.

**Key idea:** Scan backwards, pop `left` and then `right`, and push `left + right + op`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string prefixToPostfix(const string& expression) {
    vector<string> parts;
    for (int i = (int)expression.size() - 1; i >= 0; i--) {
        char c = expression[i];
        if (isalnum((unsigned char)c)) {
            parts.push_back(string(1, c));
            continue;
        }
        string left = parts.back();
        parts.pop_back();
        parts.back() = left + parts.back() + c;
    }
    return parts.back();
}

int main() {
    assert(prefixToPostfix("*+ab-cd") == "ab+cd-*");
    assert(prefixToPostfix("q") == "q");
    assert(prefixToPostfix("-a-bc") == "abc--");
    assert(prefixToPostfix("--abc") == "ab-c-");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) worst case time from string copies, and O(n) space.

### P7. Minimum Add to Make Parentheses Valid ([LeetCode 921](https://leetcode.com/problems/minimum-add-to-make-parentheses-valid/), Medium)

**Problem:** A string has only `(` and `)`. One move inserts one parenthesis anywhere. Find the fewest moves that make the string valid.

**Example:** `"()))(("` gives `4`: two `)` need an opener, and two `(` need a closer.

**Pattern:** Greedy

**How to recognize it:** "Minimum insertions to make valid" with one bracket type. Only the unmatched brackets matter, and counters can count them.

**Brute force:** Try all strings made with 0, 1, 2, ... insertions until one is valid. The number of candidates grows exponentially with the number of insertions.

**Key idea:** Keep `open`, the openers that still wait. A `)` uses one if it can. If none waits, this `)` needs a new `(`. At the end, each waiting opener needs a `)`.

**Dry run:** on `"()))(("`.

| Character | `(` | `)` | `)` | `)` | `(` | `(` |
|---|---|---|---|---|---|---|
| `open` | 1 | 0 | 0 | 0 | 1 | 2 |
| `added` | 0 | 0 | 1 | 2 | 2 | 2 |

The answer is `added + open = 4`.

**Why no fewer moves work:** Say the balance (see section 4) drops to `-m` at its lowest during the scan, and ends at `t`. One inserted `(` raises any balance by at most 1, so you need at least `m` of them. The final balance must be 0, so the number of `)` you add is `t` plus the number of `(` you add. That is at least `t + m`. The loop adds exactly `m` openers and `t + m` closers.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minAddToMakeValid(string s) {
        int open = 0, added = 0;
        for (char c : s) {
            if (c == '(') open++;
            else if (open > 0) open--;
            else added++;  // nothing to close, so an opener must be inserted
        }
        return added + open;
    }
};

int main() {
    Solution solution;
    assert(solution.minAddToMakeValid("()))((") == 4);
    assert(solution.minAddToMakeValid("(((") == 3);
    assert(solution.minAddToMakeValid("()") == 0);
    assert(solution.minAddToMakeValid(")(") == 2);  // equal counts, still invalid
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for one pass. O(1) space for two counters.

### P8. Evaluate Reverse Polish Notation ([LeetCode 150](https://leetcode.com/problems/evaluate-reverse-polish-notation/), Medium)

**Problem:** Evaluate a valid postfix expression given as a list of tokens. Each token is an integer or one of `+ - * /`. Division truncates toward zero, there is no division by zero, and all results fit in 32 bits.

**Example:** `["4","13","5","/","+"]` gives `6`, because `13 / 5` is 2 and `4 + 2` is 6.

**Pattern:** Stack simulation

**How to recognize it:** "Reverse Polish Notation" is the other name for postfix.

**Brute force:** Rewrite the list after each operation, as in P1. O(n^2).

**Key idea:** The same as [P1](#p1-evaluate-a-postfix-expression-classic-easy). The new trap is the token test: `"-11"` starts with `-` but is a number. An operator is a token of length 1 that is one of the four symbols.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int evalRPN(vector<string>& tokens) {
        vector<long long> values;
        for (const string& token : tokens) {
            if (token != "+" && token != "-" && token != "*" && token != "/") {
                values.push_back(stoll(token));  // handles negative numbers
                continue;
            }
            long long right = values.back();
            values.pop_back();
            long long& left = values.back();
            if (token == "+") left += right;
            else if (token == "-") left -= right;
            else if (token == "*") left *= right;
            else left /= right;
        }
        return (int)values.back();
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<string> tokens) { return solution.evalRPN(tokens); };
    assert(run({"4", "13", "5", "/", "+"}) == 6);
    assert(run({"2", "1", "+", "3", "*"}) == 9);
    assert(run({"-11"}) == -11);               // one negative number
    assert(run({"7", "-2", "/"}) == -3);       // not -4
    assert(run({"10", "6", "9", "3", "+", "-11", "*", "/", "*", "17", "+", "5", "+"}) == 22);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each token is handled once and has bounded length. O(n) space for the stack.

**Follow-up:** "Add more operators." Keep a hash map from the symbol to a function, and record how many operands each one takes.

### P9. Minimum Remove to Make Valid Parentheses ([LeetCode 1249](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/), Medium)

**Problem:** A string has lowercase letters, `(` and `)`. Remove the fewest parentheses so that the rest is valid. Return any such string.

**Example:** `"a)b(c)d("` gives `"ab(c)d"`: the first `)` and the last `(` have no partner.

**Pattern:** Stack simulation

**How to recognize it:** You must output a string, so you need to know **which** brackets are unmatched, not only how many.

**Brute force:** Try removing every set of parentheses, smallest sets first. Exponential.

**Key idea:** Push the **index** of each `(`. A `)` with an empty stack is unmatched, so mark it. Indexes left on the stack are unmatched openers, so mark them too. Delete all marked characters. By the same balance argument as in P7, no smaller set of removals works.

**Dry run:** on `"a)b(c)d("`. At index 1, `)` finds an empty stack: mark it. Index 3 is pushed. Index 5 pops it. Index 7 is pushed and stays: mark it. The result is `"ab(c)d"`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string minRemoveToMakeValid(string s) {
        vector<int> openAt;  // indexes of openers that have no partner yet
        for (int i = 0; i < (int)s.size(); i++) {
            if (s[i] == '(') {
                openAt.push_back(i);
            } else if (s[i] == ')') {
                if (openAt.empty()) s[i] = '*';  // '*' is not a possible input
                else openAt.pop_back();
            }
        }
        for (int i : openAt) s[i] = '*';
        s.erase(remove(s.begin(), s.end(), '*'), s.end());  // one O(n) pass
        return s;
    }
};

int main() {
    Solution solution;
    assert(solution.minRemoveToMakeValid("a)b(c)d") == "ab(c)d");
    assert(solution.minRemoveToMakeValid("a)b(c)d(") == "ab(c)d");
    assert(solution.minRemoveToMakeValid("))((") == "");
    assert(solution.minRemoveToMakeValid("abc") == "abc");
    assert(solution.minRemoveToMakeValid("(a(b(c)d)") == "a(b(c)d)");  // the first '(' goes
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: one scan and one erase pass. O(n) space for the stack.

**Edge cases:** the whole result can be empty. Do not call `erase` once for each bad character, because that is O(n^2).

### P10. Score of Parentheses ([LeetCode 856](https://leetcode.com/problems/score-of-parentheses/), Medium)

**Problem:** A valid parentheses string has a score. `()` scores 1. Two valid strings side by side add their scores. `(A)` with a non-empty valid `A` scores twice the score of `A`. Find the score. The length is at most 50.

**Example:** `"(()(()))"` gives `6`: it is `2 * (1 + 2 * 1)`.

**Pattern:** Stack simulation

**How to recognize it:** The score is defined by nesting. The inside must be finished before the outside can be computed.

**Brute force:** Recursively split the string into top-level groups, rescanning at each level. O(n^2).

**Key idea:** Keep one running score for each depth. `(` starts a new score of 0. `)` closes it: it is worth `max(2 * inner, 1)`, which you add to the level below.

**Dry run:** on `"(()(()))"`.

| Read | Scores, outermost first |
|---|---|
| start | `0` |
| `(` `(` | `0 0 0` |
| `)` empty group, worth 1 | `0 1` |
| `(` `(` | `0 1 0 0` |
| `)` empty group, worth 1 | `0 1 1` |
| `)` worth 2 * 1 = 2 | `0 3` |
| `)` worth 2 * 3 = 6 | `6` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int scoreOfParentheses(string s) {
        vector<int> score{0};  // the bottom entry is the answer
        for (char c : s) {
            if (c == '(') {
                score.push_back(0);
            } else {
                int inner = score.back();
                score.pop_back();
                score.back() += max(2 * inner, 1);
            }
        }
        return score.back();
    }
};

// O(1) space: each "()" is worth 2^(number of groups around it).
int scoreByDepth(const string& s) {
    int depth = 0, total = 0;
    for (int i = 0; i < (int)s.size(); i++) {
        depth += s[i] == '(' ? 1 : -1;
        if (s[i] == ')' && s[i - 1] == '(') total += 1 << depth;
    }
    return total;
}

int main() {
    Solution solution;
    vector<pair<string, int>> cases = {
        {"()", 1}, {"(())", 2}, {"()()", 2}, {"(()(()))", 6}, {"((()))()", 5}};
    for (auto& [text, expected] : cases) {
        assert(solution.scoreOfParentheses(text) == expected);
        assert(scoreByDepth(text) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for one pass. The stack version uses O(n) space, and the depth version uses O(1).

**Follow-up:** "Why does the depth version work?" The rules say each surrounding pair doubles, and side-by-side parts add. So the total is a sum over the innermost `()` pairs.

### P11. Infix to postfix conversion (Classic, Medium)

**Problem:** Convert an infix expression with `+ - * / ^` and parentheses to postfix. There is no unary minus.

**Example:** `"a+b*(c-d)/e"` gives `"abcd-*e/+"`.

**Pattern:** Expression parsing

**How to recognize it:** "Convert infix to postfix", or "respect precedence with a stack". An operator cannot be written until you know its right side is finished.

**Brute force:** Find the operator that is applied last, then convert both sides recursively. Each level rescans the text, so it is O(n^2).

**Key idea:** This is Dijkstra's **shunting yard** algorithm. Operands go straight to the output, because their order never changes. Operators wait on a stack:

1. `(`: push it.
2. `)`: pop to the output until `(`. Throw both parentheses away.
3. Operator: while the top operator has **higher** precedence, or **equal** precedence and the new one is left associative, pop it to the output. It got its whole right side. Then push the new one. A `(` on top stops the popping.
4. At the end, pop everything.

**Dry run:** on `"a+b*(c-d)/e"`.

| Read | Operator stack (top on the right) | Output |
|---|---|---|
| `a` | empty | `a` |
| `+` | `+` | `a` |
| `b` | `+` | `ab` |
| `*` stronger than `+` | `+ *` | `ab` |
| `(` | `+ * (` | `ab` |
| `c` | `+ * (` | `abc` |
| `-` stops at `(` | `+ * ( -` | `abc` |
| `d` | `+ * ( -` | `abcd` |
| `)` | `+ *` | `abcd-` |
| `/` equals `*`: pop `*` | `+ /` | `abcd-*` |
| `e` | `+ /` | `abcd-*e` |
| end | empty | `abcd-*e/+` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int precedence(char op) {
    if (op == '^') return 3;
    if (op == '*' || op == '/') return 2;
    if (op == '+' || op == '-') return 1;
    return 0;  // '(' is weaker than everything, so it is never popped by an operator
}

string infixToPostfix(const string& infix) {
    string output, ops;  // ops is a string used as a stack
    for (char c : infix) {
        if (isalnum((unsigned char)c)) {
            output += c;
        } else if (c == '(') {
            ops.push_back(c);
        } else if (c == ')') {
            while (ops.back() != '(') {
                output += ops.back();
                ops.pop_back();
            }
            ops.pop_back();
        } else {
            while (!ops.empty() && (precedence(ops.back()) > precedence(c) ||
                                    (precedence(ops.back()) == precedence(c) && c != '^'))) {
                output += ops.back();
                ops.pop_back();
            }
            ops.push_back(c);
        }
    }
    output.append(ops.rbegin(), ops.rend());  // top of the stack first
    return output;
}

int main() {
    assert(infixToPostfix("a+b*(c-d)/e") == "abcd-*e/+");
    assert(infixToPostfix("a") == "a");
    assert(infixToPostfix("((a))") == "a");
    assert(infixToPostfix("a-b-c") == "ab-c-");   // left associative
    assert(infixToPostfix("a^b^c") == "abc^^");   // right associative
    assert(infixToPostfix("(a+b)*(c-d)") == "ab+cd-*");
    assert(infixToPostfix("a*b^c+d") == "abc^*d+");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each operator and `(` is pushed once and popped at most once. O(n) space for the stack and the output.

**Follow-up:** "Evaluate instead of converting." Replace the output with a value stack, and apply an operator at the moment you would write it. That is [P17](#p17-basic-calculator-iii-leetcode-772-hard-premium).

### P12. Infix to prefix conversion (Classic, Medium)

**Problem:** Convert an infix expression with `+ - * / ^` and parentheses to prefix. There is no unary minus.

**Example:** `"(a+b)*c-d"` gives `"-*+abcd"`.

**Pattern:** Expression parsing

**How to recognize it:** "Convert infix to prefix". It is the mirror image of P11: the operator must be written **before** its parts, so build the answer backwards.

**Brute force:** Recursive splitting at the last operator, O(n^2).

**Key idea:**

1. Reverse the input, and swap every `(` with `)`.
2. Run the shunting yard with the equal-precedence rule **flipped**: pop an equal operator only when it is `^`.
3. Reverse the output.

The flip is needed because reversing the text also reverses the direction of associativity.

**Dry run:** on `"(a+b)*c-d"`. Reversed and swapped, it is `"d-c*(b+a)"`.

| Read | Operator stack | Output |
|---|---|---|
| `d` `-` `c` | `-` | `dc` |
| `*` stronger than `-` | `- *` | `dc` |
| `(` `b` `+` `a` | `- * ( +` | `dcba` |
| `)` | `- *` | `dcba+` |
| end | empty | `dcba+*-` |

Reversed, the output is `-*+abcd`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int precedence(char op) {
    if (op == '^') return 3;
    if (op == '*' || op == '/') return 2;
    if (op == '+' || op == '-') return 1;
    return 0;
}

string infixToPrefix(string infix) {
    reverse(infix.begin(), infix.end());
    for (char& c : infix) {
        if (c == '(') c = ')';
        else if (c == ')') c = '(';
    }
    string output, ops;
    for (char c : infix) {
        if (isalnum((unsigned char)c)) {
            output += c;
        } else if (c == '(') {
            ops.push_back(c);
        } else if (c == ')') {
            while (ops.back() != '(') {
                output += ops.back();
                ops.pop_back();
            }
            ops.pop_back();
        } else {
            // Flipped compared with postfix: only '^' pops its equal.
            while (!ops.empty() && (precedence(ops.back()) > precedence(c) ||
                                    (precedence(ops.back()) == precedence(c) && c == '^'))) {
                output += ops.back();
                ops.pop_back();
            }
            ops.push_back(c);
        }
    }
    output.append(ops.rbegin(), ops.rend());
    reverse(output.begin(), output.end());
    return output;
}

int main() {
    assert(infixToPrefix("(a+b)*c-d") == "-*+abcd");
    assert(infixToPrefix("a") == "a");
    assert(infixToPrefix("a-b-c") == "--abc");   // not "-a-bc"
    assert(infixToPrefix("a^b^c") == "^a^bc");
    assert(infixToPrefix("a+b*c") == "+a*bc");
    assert(infixToPrefix("a/b*c") == "*/abc");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: two reversals and one pass. O(n) space.

**Follow-up:** "Avoid the reversal trick." Keep a stack of operand strings and a stack of operators. When you pop an operator, join `op + left + right`. The P11 popping rule then works unchanged, but string copies can cost O(n^2).

### P13. Basic Calculator II ([LeetCode 227](https://leetcode.com/problems/basic-calculator-ii/), Medium)

**Problem:** Evaluate a valid expression with non-negative integers, `+ - * /` and spaces. There are no parentheses and no unary operators. Division truncates toward zero, and all results fit in 32 bits.

**Example:** `"10-3*4/5+2"` gives `10`: `3 * 4 / 5` is 2, and `10 - 2 + 2` is 10.

**Pattern:** Expression parsing

**How to recognize it:** A calculator with two precedence levels and no brackets. A `+` or `-` cannot be applied yet if a `*` or `/` follows.

**Brute force:** Store all tokens. Apply the first `*` or `/` and shift the rest, until none is left. Then add. O(n^2).

**Key idea:** The value is a sum of **terms**. Keep `total` (finished terms) and `lastTerm` (the term that may still grow). When a number ends, look at the operator **before** it:

- `+` or `-`: the old term is finished. Add it to `total`, and start a new term, positive or negative.
- `*` or `/`: apply it to `lastTerm`.

**Dry run:** on `"10-3*4/5+2"`.

| Number | Operator before it | `total` | `lastTerm` |
|---|---|---|---|
| 10 | `+` (assumed) | 0 | 10 |
| 3 | `-` | 10 | -3 |
| 4 | `*` | 10 | -12 |
| 5 | `/` | 10 | -2 |
| 2 | `+` | 8 | 2 |

The answer is `total + lastTerm = 10`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int calculate(string s) {
        long long total = 0, lastTerm = 0, number = 0;
        char op = '+';  // the operator in front of the current number
        int n = s.size();
        for (int i = 0; i <= n; i++) {
            char c = i < n ? s[i] : '+';  // an extra '+' finishes the last number
            if (c == ' ') continue;
            if (isdigit((unsigned char)c)) {
                number = number * 10 + (c - '0');
                continue;
            }
            if (op == '+' || op == '-') {
                total += lastTerm;
                lastTerm = op == '+' ? number : -number;
            } else if (op == '*') {
                lastTerm *= number;
            } else {
                lastTerm /= number;
            }
            op = c;
            number = 0;
        }
        return (int)(total + lastTerm);
    }
};

int main() {
    Solution solution;
    assert(solution.calculate("3+2*2") == 7);
    assert(solution.calculate(" 3+5 / 2 ") == 5);
    assert(solution.calculate("10-3*4/5+2") == 10);
    assert(solution.calculate("42") == 42);
    assert(solution.calculate("14-3/2") == 13);          // -(3/2) is -1
    assert(solution.calculate("2147483647") == 2147483647);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for one pass. O(1) space, because two numbers replace the whole stack of terms.

**Edge cases:** numbers with many digits, spaces anywhere between tokens, and the last number, which has no operator after it.

**Follow-up:** "Add parentheses." See [P17](#p17-basic-calculator-iii-leetcode-772-hard-premium).

### P14. Valid Parenthesis String ([LeetCode 678](https://leetcode.com/problems/valid-parenthesis-string/), Medium)

**Problem:** A string has `(`, `)` and `*`. Each `*` may become `(`, `)` or nothing. Can the string be made valid?

**Example:** `"(*))"` gives `true`, with `*` as `(`. `"*("` gives `false`.

**Pattern:** Greedy

**How to recognize it:** A parentheses check where some characters are not decided yet. There are many possible balances, not one.

**Brute force:** Try all 3 choices for every `*`: O(3^k * n) for `k` stars.

**Key idea:** After each character, the possible balances (never negative) form an unbroken range `low..high`. So store only its two ends.

- `(` moves both ends up. `)` moves both down.
- `*` moves `low` down and `high` up.
- If `high < 0`, every choice has failed. If only `low < 0`, raise it to 0, because negative balances are not allowed.

At the end, the answer is `low == 0`. This works in both directions, because the range holds exactly the reachable balances: 0 is in it if and only if some choice is valid. It stays unbroken because shifting a range, or widening it by one on each side, leaves no holes.

**Dry run:** on `"(*))"`.

| Character | `low` | `high` |
|---|---|---|
| `(` | 1 | 1 |
| `*` | 0 | 2 |
| `)` | 0 (raised from -1) | 1 |
| `)` | 0 (raised from -1) | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool checkValidString(string s) {
        int low = 0, high = 0;  // smallest and largest possible count of waiting openers
        for (char c : s) {
            low += c == '(' ? 1 : -1;    // ')' and '*' can both lower the balance
            high += c == ')' ? -1 : 1;   // '(' and '*' can both raise it
            if (high < 0) return false;  // too many ')' under every choice
            low = max(low, 0);
        }
        return low == 0;
    }
};

int main() {
    Solution solution;
    assert(solution.checkValidString("(*))"));
    assert(solution.checkValidString("*"));      // the star becomes nothing
    assert(!solution.checkValidString("*("));    // the star is on the wrong side
    assert(!solution.checkValidString("("));
    assert(!solution.checkValidString(")*("));
    assert(solution.checkValidString("((**"));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(1) space.

**Follow-up:** "Say what each `*` becomes." Keep two stacks of indexes, one for `(` and one for `*`. A `)` takes an opener first, else a star. At the end, pair each leftover `(` with a later `*`, which becomes `)`.

### P15. Ternary Expression Parser ([LeetCode 439](https://leetcode.com/problems/ternary-expression-parser/), Medium, Premium)

**Problem:** Evaluate a valid nested expression of the form `c?x:y`, where `c` is `T` or `F`. Every value is one character: a digit, `T` or `F`. Nested forms group from the right.

**Example:** `"T?T?F:5:3"` gives `"F"`. It reads as `T?(T?F:5):3`.

**Pattern:** Expression parsing

**How to recognize it:** "Groups right to left" and arbitrary nesting. The **last** `?` is always followed by two plain values, so it can be solved first.

**Brute force:** Find the last `?`, replace its five characters with the result, and repeat. O(n^2).

**Key idea:** Scan from right to left and push characters. When the top of the stack is `?`, the current character is a condition. Pop `?`, the first value, `:` and the second value. Push the chosen value.

**Dry run:** on `"T?T?F:5:3"`.

| Read (right to left) | Action | Stack (top on the right) |
|---|---|---|
| `3` `:` `5` `:` `F` `?` | push each | `3 : 5 : F ?` |
| `T` | choose `F` over `5` | `3 : F` |
| `?` | push | `3 : F ?` |
| `T` | choose `F` over `3` | `F` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string parseTernary(string expression) {
        string st;
        for (int i = (int)expression.size() - 1; i >= 0; i--) {
            char c = expression[i];
            if (st.empty() || st.back() != '?') {
                st.push_back(c);
                continue;
            }
            st.pop_back();  // '?'
            char whenTrue = st.back();
            st.pop_back();
            st.pop_back();  // ':'
            char whenFalse = st.back();
            st.back() = c == 'T' ? whenTrue : whenFalse;
        }
        return st;  // exactly one value is left
    }
};

int main() {
    Solution solution;
    assert(solution.parseTernary("F?1:T?4:5") == "4");
    assert(solution.parseTernary("T?2:3") == "2");
    assert(solution.parseTernary("T?T?F:5:3") == "F");  // nesting in the first branch
    assert(solution.parseTernary("F?T?1:2:F?3:4") == "4");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each character is pushed and popped at most once. O(n) space.

**Follow-up:** "Solve it left to right." Use recursive descent: read one character. If a `?` follows, parse the first branch, skip `:`, parse the second, and return one of them. Both branches must be parsed so that the position moves past them.

### P16. Basic Calculator ([LeetCode 224](https://leetcode.com/problems/basic-calculator/), Hard)

**Problem:** Evaluate a valid expression with non-negative integers, `+`, `-`, parentheses and spaces. `-` may also be unary, as in `-(2+3)`. `+` is never unary, no two operators are adjacent, and all results fit in 32 bits.

**Example:** `"1-(2-(3+4))"` gives `6`.

**Pattern:** Expression parsing

**How to recognize it:** Only `+` and `-`, so there is no precedence. The only problem is that a `-` before `(` affects the whole group.

**Brute force:** Repeatedly find an innermost pair of parentheses, evaluate it, and rewrite the string. O(n^2).

**Key idea:** Keep a running `total` and the `sign` of the next item. On `(`, save both and start from zero. On `)`, the finished group is one number: `saved total + saved sign * group`.

**Dry run:** on `"1-(2-(3+4))"`.

| Read | `total` | `sign` | Saved (total, sign) |
|---|---|---|---|
| `1` `-` | 1 | -1 | |
| `(` | 0 | +1 | (1, -1) |
| `2` `-` | 2 | -1 | (1, -1) |
| `(` | 0 | +1 | (1, -1) (2, -1) |
| `3` `+` `4` | 7 | +1 | (1, -1) (2, -1) |
| `)` 2 + (-1) * 7 | -5 | +1 | (1, -1) |
| `)` 1 + (-1) * (-5) | 6 | +1 | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int calculate(string s) {
        long long total = 0;
        int sign = 1;
        vector<pair<long long, int>> saved;  // (total, sign) outside each open bracket
        int n = s.size();
        for (int i = 0; i < n; i++) {
            char c = s[i];
            if (isdigit((unsigned char)c)) {
                long long number = 0;
                while (i < n && isdigit((unsigned char)s[i])) number = number * 10 + (s[i++] - '0');
                i--;  // the for loop will step forward again
                total += sign * number;
            } else if (c == '+') {
                sign = 1;
            } else if (c == '-') {
                sign = -1;  // a leading unary minus needs no special case: total is 0
            } else if (c == '(') {
                saved.push_back({total, sign});
                total = 0;
                sign = 1;
            } else if (c == ')') {
                auto [outerTotal, outerSign] = saved.back();
                saved.pop_back();
                total = outerTotal + outerSign * total;
            }
        }
        return (int)total;
    }
};

int main() {
    Solution solution;
    assert(solution.calculate("1-(2-(3+4))") == 6);
    assert(solution.calculate("(1+(4+5+2)-3)+(6+8)") == 23);
    assert(solution.calculate(" 2-1 + 2 ") == 3);
    assert(solution.calculate("-(2+3)") == -5);
    assert(solution.calculate("1-(-2)") == 3);
    assert(solution.calculate("0") == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each character is read once. O(n) space for deep nesting.

**Edge cases:** a leading minus, a minus before `(`, spaces inside the string, and very deep nesting. The explicit stack is safer than recursion for deep nesting.

### P17. Basic Calculator III ([LeetCode 772](https://leetcode.com/problems/basic-calculator-iii/), Hard, Premium)

**Problem:** Evaluate a valid expression with non-negative integers, `+ - * /` and parentheses. Division truncates toward zero, and all intermediate results fit in 32 bits.

**Example:** `"2*(3+4*2)-6/4"` gives `21`: `2 * 11 - 1`.

**Pattern:** Expression parsing

**How to recognize it:** It has everything: two precedence levels **and** nesting. Neither the P13 trick nor the P16 trick is enough alone.

**Brute force:** Repeatedly find the next operation to perform, apply it, and rewrite the string. O(n^2).

**Key idea:** Run the shunting yard of [P11](#p11-infix-to-postfix-conversion-classic-medium), but apply each operator as soon as you would write it. One stack holds values, and one holds waiting operators. All four operators are left associative, so a new operator first applies every waiting one with **equal or higher** precedence. (The recursive descent code of section 6 also solves this.)

**Dry run:** on `"2*(3+4*2)-6/4"`.

| Read | Values | Operators |
|---|---|---|
| `2` `*` `(` `3` `+` | `2 3` | `* ( +` |
| `4` `*` | `2 3 4` | `* ( + *` |
| `2` | `2 3 4 2` | `* ( + *` |
| `)` apply `*`, then `+` | `2 11` | `*` |
| `-` apply `*` first | `22` | `-` |
| `6` `/` | `22 6` | `- /` |
| `4` | `22 6 4` | `- /` |
| end: apply `/`, then `-` | `21` | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static int precedence(char op) { return op == '+' || op == '-' ? 1 : 2; }

    static void applyTop(vector<long long>& values, vector<char>& ops) {
        char op = ops.back();
        ops.pop_back();
        long long right = values.back();
        values.pop_back();
        long long& left = values.back();
        if (op == '+') left += right;
        else if (op == '-') left -= right;
        else if (op == '*') left *= right;
        else left /= right;
    }

public:
    int calculate(string s) {
        vector<long long> values;
        vector<char> ops;
        int n = s.size();
        for (int i = 0; i < n; i++) {
            char c = s[i];
            if (isdigit((unsigned char)c)) {
                long long number = 0;
                while (i < n && isdigit((unsigned char)s[i])) number = number * 10 + (s[i++] - '0');
                i--;
                values.push_back(number);
            } else if (c == '(') {
                ops.push_back(c);
            } else if (c == ')') {
                while (ops.back() != '(') applyTop(values, ops);
                ops.pop_back();
            } else if (c != ' ') {
                while (!ops.empty() && ops.back() != '(' && precedence(ops.back()) >= precedence(c))
                    applyTop(values, ops);
                ops.push_back(c);
            }
        }
        while (!ops.empty()) applyTop(values, ops);
        return (int)values.back();
    }
};

int main() {
    Solution solution;
    assert(solution.calculate("2*(3+4*2)-6/4") == 21);
    assert(solution.calculate("2*(5+5*2)/3+(6/2+8)") == 21);
    assert(solution.calculate("8-4-2") == 2);          // equal precedence goes left first
    assert(solution.calculate("((7))") == 7);
    assert(solution.calculate("(2-9)/2") == -3);       // -7 / 2
    assert(solution.calculate("(2+6*3+5-(3*14/7+2)*5)+3") == -12);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each value and operator is pushed and popped at most once. O(n) space for the two stacks.

**Follow-up:** "Support unary minus and `^`." For a minus at the start or after `(`, push a 0 first. For a minus after another operator, use a separate unary operator or recursive descent. Give `^` the highest precedence, and do not let it pop another `^`.

### P18. Number of Atoms ([LeetCode 726](https://leetcode.com/problems/number-of-atoms/), Hard)

**Problem:** Count each atom in a valid chemical formula. An atom name is one capital letter plus any lowercase letters. A name or a `(...)` group may be followed by a count. Return the names in sorted order, each with its count if it is above 1. All counts fit in 32 bits.

**Example:** `"K4(ON(SO3)2)2"` gives `"K4N2O14S4"`.

**Pattern:** String parsing, Stack simulation

**How to recognize it:** Nested groups, and a multiplier that comes **after** the group. You cannot know the real counts inside a group until it closes.

**Brute force:** Expand the formula into one entry for each atom. Counts can be huge, so the expanded text can be far too long.

**Key idea:** Keep a stack of count tables, one for each open group. An atom adds to the top table. `(` pushes an empty table. `)` pops the table, multiplies it by the number that follows, and merges it into the table below.

**Dry run:** on `"K4(ON(SO3)2)2"`.

| Read | Tables, outermost first |
|---|---|
| `K4` | `{K4}` |
| `(ON` | `{K4} {N1 O1}` |
| `(SO3` | `{K4} {N1 O1} {O3 S1}` |
| `)2` | `{K4} {N1 O7 S2}` |
| `)2` | `{K4 N2 O14 S4}` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string countOfAtoms(string formula) {
        vector<map<string, long long>> levels(1);  // map keeps the names sorted
        int i = 0, n = formula.size();
        auto readCount = [&]() {
            long long count = 0;
            while (i < n && isdigit((unsigned char)formula[i])) count = count * 10 + (formula[i++] - '0');
            return count == 0 ? 1 : count;  // no digits means one
        };
        while (i < n) {
            if (formula[i] == '(') {
                levels.emplace_back();
                i++;
            } else if (formula[i] == ')') {
                i++;
                long long times = readCount();
                map<string, long long> inner = move(levels.back());
                levels.pop_back();
                for (auto& [name, count] : inner) levels.back()[name] += count * times;
            } else {
                int start = i++;  // the capital letter
                while (i < n && islower((unsigned char)formula[i])) i++;
                string name = formula.substr(start, i - start);
                levels.back()[name] += readCount();
            }
        }
        string result;
        for (auto& [name, count] : levels[0]) {
            result += name;
            if (count > 1) result += to_string(count);
        }
        return result;
    }
};

int main() {
    Solution solution;
    assert(solution.countOfAtoms("K4(ON(SO3)2)2") == "K4N2O14S4");
    assert(solution.countOfAtoms("H2O") == "H2O");
    assert(solution.countOfAtoms("Mg(OH)2") == "H2MgO2");
    assert(solution.countOfAtoms("Be12") == "Be12");        // two-letter name, two-digit count
    assert(solution.countOfAtoms("((H))") == "H");          // groups without a count
    assert(solution.countOfAtoms("HeH(He2)10") == "HHe21");
    cout << "All tests passed\n";
}
```

**Complexity:** For length n, a table entry is merged once for each group around it. That is at most n entries times n levels, and each merge is one map operation with O(log n) name comparisons. Real atom names are short, so count a comparison as O(1). The time is then O(n^2 log n) in the worst case. The space is O(n) for the tables.

**Follow-up:** "Make it faster for deep nesting." Scan from right to left. Keep a stack of multipliers: `)` with its count raises the current multiplier, and `(` restores the old one. Each atom is then added to one map only once, for O(n log n).

### P19. Longest Valid Parentheses ([LeetCode 32](https://leetcode.com/problems/longest-valid-parentheses/), Hard)

**Problem:** A string has only `(` and `)`. Find the length of the longest valid **substring** (a part with no gaps).

**Example:** `")()())"` gives `4`, from `"()()"`.

**Pattern:** Stack simulation

**How to recognize it:** "Longest valid substring". You need lengths, so you need positions.

**Brute force:** From each start, scan right with a balance counter, stop when it goes negative, and record each length where it is 0. O(n^2) time.

**Key idea:** The stack holds indexes. Its bottom is the **base**: the index of the last unmatched `)`. No valid substring can cross it. The entries above the base are waiting openers.

- `(`: push the index.
- `)`: pop. If the stack is now empty, this `)` is unmatched, so push it as the new base. Otherwise the valid part ending here has length `i - top`.

Start with `-1` as the base.

**Dry run:** on `")()())"`.

| i | Character | Stack after | Length | Best |
|---|---|---|---|---|
| 0 | `)` | `0` | new base | 0 |
| 1 | `(` | `0 1` | | 0 |
| 2 | `)` | `0` | 2 | 2 |
| 3 | `(` | `0 3` | | 2 |
| 4 | `)` | `0` | 4 | 4 |
| 5 | `)` | `5` | new base | 4 |

**O(1) space: two passes.** Scan left to right and count both kinds. When the counts are equal, record `2 * close`. When `close > open`, reset both. This misses `"(()"`, because the extra `(` keeps the counts apart. So scan again from the right, and reset when `open > close`.

Every recorded length is valid: since the last reset the balance never went negative, and now it is 0. Also, nothing is missed. In the whole string, every unmatched `)` is to the left of every unmatched `(`, because a `)` that comes after a waiting `(` finds a partner. A longest valid block is bounded by unmatched brackets or string ends. If no unmatched `(` is left of the block, the first pass starts it fresh. If one is, no unmatched `)` is right of the block, so the second pass starts it fresh.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int longestValidParentheses(string s) {
        vector<int> st{-1};  // base index, then the indexes of waiting openers
        int best = 0;
        for (int i = 0; i < (int)s.size(); i++) {
            if (s[i] == '(') {
                st.push_back(i);
                continue;
            }
            st.pop_back();
            if (st.empty()) st.push_back(i);  // unmatched ')': new base
            else best = max(best, i - st.back());
        }
        return best;
    }
};

int twoPass(const string& s) {
    int n = s.size(), best = 0;
    for (int direction : {1, -1}) {
        char opener = direction == 1 ? '(' : ')';  // read backwards, ')' opens
        int open = 0, close = 0;
        for (int step = 0; step < n; step++) {
            int i = direction == 1 ? step : n - 1 - step;
            if (s[i] == opener) open++;
            else close++;
            if (open == close) best = max(best, 2 * close);
            else if (close > open) open = close = 0;
        }
    }
    return best;
}

int main() {
    Solution solution;
    vector<pair<string, int>> cases = {{")()())", 4}, {"", 0}, {"(()", 2}, {"()(()", 2},
                                       {"()(())", 6}, {"))((", 0}};
    for (auto& [text, expected] : cases) {
        assert(solution.longestValidParentheses(text) == expected);
        assert(twoPass(text) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Both versions take O(n) time. The stack version uses O(n) space, and the two-pass version uses O(1).

**Follow-up:** "Use DP." Let `dp[i]` be the length of the longest valid substring that **ends** at `i`. It can be nonzero only for a `)`. Let `j = i - dp[i-1] - 1`. If `j >= 0` and `s[j]` is `(`, then `dp[i] = dp[i-1] + 2 + dp[j-1]`, where a `dp` index below 0 counts as 0.

## Common pitfalls

1. **Swapping the operands.** In postfix, `values.back()` is the **right** operand. In a backward prefix scan, it is the left one. Test with `-` or `/`, because `+` hides the bug.
2. **Treating `^` like `-`.** Popping an equal `^` gives `(2^3)^2 = 64` instead of 512.
3. **Reusing the postfix loop for prefix.** Without the flipped rule, `a-b-c` becomes `-a-bc`, which means `a-(b-c)`.
4. **Reading numbers one digit at a time.** Build them with `number * 10 + digit`. In a token list, `token[0] == '-'` does not mean it is an operator.
5. **Forgetting the end.** The last number must be applied, and waiting operators must be popped after the loop.
6. **Checking only the final balance.** `)(` ends at 0 and is invalid. The balance must never go negative.
7. **Inserting 0 for every unary minus.** It turns `2*-3` into `2*0-3`.
8. **Ignoring overflow.** Use `long long` inside a calculator, even when the answer fits in `int`. If the problem gives no limit, ask what happens on overflow and on division by zero.

## Practice list

- [ ] [Maximum Nesting Depth of the Parentheses](https://leetcode.com/problems/maximum-nesting-depth-of-the-parentheses/) (LeetCode 1614, Easy): the largest value of the balance.
- [ ] [Minimum Insertions to Balance a Parentheses String](https://leetcode.com/problems/minimum-insertions-to-balance-a-parentheses-string/) (LeetCode 1541, Medium): each `(` now needs two closers in a row.
- [ ] [Minimum Number of Swaps to Make the String Balanced](https://leetcode.com/problems/minimum-number-of-swaps-to-make-the-string-balanced/) (LeetCode 1963, Medium): count the unmatched pairs, then see how many one swap fixes.
- [ ] [Check if a Parentheses String Can Be Valid](https://leetcode.com/problems/check-if-a-parentheses-string-can-be-valid/) (LeetCode 2116, Medium): check the length is even, then scan from both sides.
- [ ] [Mini Parser](https://leetcode.com/problems/mini-parser/) (LeetCode 385, Medium): a stack of lists that are still open.
- [ ] [Parsing A Boolean Expression](https://leetcode.com/problems/parsing-a-boolean-expression/) (LeetCode 1106, Hard): collect values until `)`, then apply the operator in front.
- [ ] [Parse Lisp Expression](https://leetcode.com/problems/parse-lisp-expression/) (LeetCode 736, Hard): recursive descent with a map of variables for each scope.
- [ ] [Basic Calculator IV](https://leetcode.com/problems/basic-calculator-iv/) (LeetCode 770, Hard): the values on the stack become polynomials.
- [ ] [Tag Validator](https://leetcode.com/problems/tag-validator/) (LeetCode 591, Hard): a stack of open tag names, with careful scanning.

## Interview questions

<details>
<summary><strong>Q1. Why does postfix need no parentheses?</strong></summary>

Each operator takes a fixed number of operands, and it appears right after they are complete. So it always applies to the two newest values on the stack. The order of the operators already says what binds first. This fails if one symbol can be both unary and binary, so unary minus needs its own symbol.

</details>

<details>
<summary><strong>Q2. The shunting yard has a loop inside a loop. Why is it O(n)?</strong></summary>

Each operator and each opening parenthesis is pushed once. It can be popped only once. So all the runs of the inner loop together do at most n pops, and the total work is O(n).

</details>

<details>
<summary><strong>Q3. How do you handle unary minus?</strong></summary>

A minus is unary when it starts the expression or follows `(` or another operator. With only `+` and `-`, a sign variable handles it with no extra code. In a full calculator, I make it a grammar rule, where a factor may be a minus followed by a factor. I also ask how it should combine with power, because `-2^2` is a matter of convention.

</details>

<details>
<summary><strong>Q4. Two stacks or recursive descent: which would you write?</strong></summary>

For the four standard operators, either is fine. Recursive descent reads like the grammar, and a new level or rule is one more function, so I would choose it when the rules may grow. Two explicit stacks avoid deep recursion, so I would choose them when the input can be nested very deeply.

</details>

<details>
<summary><strong>Q5. When is a counter enough, and when do you need a stack?</strong></summary>

With one bracket type, the only fact that matters is how many openers wait, so a counter works in O(1) space. With several types, the order matters: `([)]` has matching counts and is still wrong, so I need a stack of characters. I also use a stack when I must report positions.

</details>
