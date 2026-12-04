# How to Use This Guide

> **Level:** Beginner · **Priority:** T1 · **Time:** 20 min · **Next:** [Study Plans](02-study-plans.md)

This chapter shows you what is in the guide and how to learn from it. Read it once, then come back to the sections on review and progress when you need them.

## Quick revision

- The goal is to read a **new** problem and know which technique solves it. Such a reusable technique is called a **pattern**.
- Study `T1` chapters first. They are the topics that interviews ask about often.
- To learn how to choose a technique, start at [How to Recognize Any Problem](../01-pattern-recognition/01-how-to-recognize-any-problem.md).
- In a solved problem, read the problem and the example, then **stop and try** before you read on.
- A problem is learned when you can code it again from an empty file, days later, and explain why it works.
- Review at growing gaps of 1, 3, 7, 14 and 30 days, each counted from the last review. If you fail, go back to 1 day.
- Tick the checklist in the [README](../README.md). Rebuilding the index keeps your ticks.

## 1. What is in the repository

The guide is a folder of Markdown files (plain text files that end in `.md`). All code is C++17. There are more than 1,200 solved problems. The top of the [README](../README.md) shows the current counts.

| Folder | What it teaches | Chapters |
|---|---|---|
| `00-start-here` | This page, study plans, Big-O, C++, the interview method, warm-ups, amortized analysis | 7 |
| `01-pattern-recognition` | How to tell which technique a problem needs | 13 |
| `02-arrays-strings-hashing` | Arrays, strings, hash tables, matrices | 8 |
| `03-linked-lists-stacks-queues` | Linked lists, stacks, queues, deques | 10 |
| `04-sorting-searching` | Sorting and binary search | 9 |
| `05-core-patterns` | Two pointers, sliding window, prefix sums, heaps and more | 23 |
| `06-recursion-backtracking-greedy` | Recursion, backtracking, divide and conquer, greedy | 9 |
| `07-trees` | Binary trees, search trees, heaps, tries | 15 |
| `08-graphs` | From graph basics to flows and matching | 19 |
| `09-dynamic-programming` | Dynamic programming (DP), from basics to optimizations | 16 |
| `10-string-algorithms` | String matching and suffix structures | 9 |
| `11-math-geometry-games` | Number theory, combinatorics, geometry, games | 12 |
| `12-advanced-data-structures` | Segment trees, Fenwick trees and other advanced structures | 12 |
| `13-design-problems` | Problems that ask you to build a class | 6 |
| `14-interview-practice` | Problem lists, mock sets, checklists, revision | 9 |

Two more folders help you:

- `index` lists every solved problem [by pattern](../index/by-pattern.md) and [by difficulty](../index/by-difficulty.md). It also lists the solved LeetCode problems [by number](../index/by-leetcode-number.md). LeetCode is a website with practice problems and an online judge (a program that tests your code).
- `tools` holds small scripts that test the code and search for problems.

## 2. Which file to open

| Your situation | Open |
|---|---|
| "I do not know where to start" | [Study Plans](02-study-plans.md) |
| "I forgot how to measure speed" | [Big-O From Zero](03-big-o-from-zero.md) |
| "I forgot the C++ tools" | [C++ and the STL for Problem Solving](04-cpp-stl-for-problem-solving.md) |
| "I struggle to write even simple loops" | [Logic Building Warm-Ups](06-logic-building-warm-ups.md) |
| "What do I say and do in the interview?" | [How to Solve Any Problem](05-how-to-solve-any-problem.md) |
| "Which technique does this problem need?" | [How to Recognize Any Problem](../01-pattern-recognition/01-how-to-recognize-any-problem.md) |
| "What do the input limits tell me?" | [Constraints Tell You the Algorithm](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md) |
| "What does this phrase in the problem mean?" | [Keyword Dictionary](../01-pattern-recognition/05-keyword-dictionary.md) |
| "Guide me from the input, or from the question" | [Decision Tree by Input Type](../01-pattern-recognition/03-decision-tree-by-input-type.md) or [by Question Goal](../01-pattern-recognition/04-decision-tree-by-question-goal.md) |
| "Two techniques both seem to fit" | [Lookalike Patterns](../01-pattern-recognition/07-lookalike-patterns.md) |
| "I have no idea at all" | [When You Do Not Recognize the Problem](../01-pattern-recognition/12-when-you-do-not-recognize-it.md) |
| "Show me how someone else chooses" | [Worked Recognition Walkthroughs](../01-pattern-recognition/08-worked-recognition-walkthroughs.md) |
| "Does this need an advanced data structure?" | [When to Use Advanced Structures](../01-pattern-recognition/13-when-to-use-advanced-structures.md) |
| "I want to revise the patterns fast" | [Pattern Cards](../01-pattern-recognition/06-pattern-cards.md) |
| "Test me on recognition" | Drills: [Easy](../01-pattern-recognition/09-recognition-drills-easy.md), [Medium](../01-pattern-recognition/10-recognition-drills-medium.md), [Hard](../01-pattern-recognition/11-recognition-drills-hard.md) |
| "I want a ready list of problems" | [The Must-Do 100](../14-interview-practice/01-must-do-100.md) or [Famous Problem Lists Mapped](../14-interview-practice/02-famous-lists-mapped.md) |
| "I have an online test" | [Online Assessment Playbook](../14-interview-practice/03-online-assessment-playbook.md) and [its tasks mapped](../14-interview-practice/09-online-assessment-tasks-mapped.md) |
| "I want a timed practice round" | [Mock Interview Sets](../14-interview-practice/04-mock-interview-sets.md) |
| "My code is wrong or crashes" | [Edge Cases and Testing](../14-interview-practice/05-edge-cases-and-testing-checklist.md) and [Common Bugs](../14-interview-practice/06-common-bugs-in-cpp.md) |
| "I need the code shapes in one place" | [Template Cheat Sheet](../14-interview-practice/07-template-cheat-sheet.md) |
| "My interview is tomorrow" | [Last-Night Revision](../14-interview-practice/08-last-night-revision.md) |

## 3. How a chapter is laid out

The topic chapters, in folders `02` to `13`, share one layout. The chapters in `00`, `01` and `14` are guides, so their layout differs.

### The line under the title

```text
Level: Intermediate · Priority: T1 · Time: 240 min · Read first: ... · Next: ...
```

- **Level** is how much background you need: `Beginner`, `Intermediate`, `Advanced` or `Expert`.
- **Priority** is how often interviews ask the topic (table below).
- **Time** is a rough study time. Your speed may differ.
- **Read first** names chapters to know before this one. **Next** is the chapter that follows.

| Priority | Meaning | Your goal |
|---|---|---|
| `T1` | Asked often | Write the code from memory and handle follow-up questions |
| `T2` | Asked sometimes | Understand it, and code it with a little thought |
| `T3` | Asked rarely, or only at the hardest companies | Know what it is and when it applies |

### The sections

| Section, in order | What is in it | How to use it |
|---|---|---|
| `Quick revision` | The main facts as bullets | Skim it first. Reread it when you review |
| `How to recognize it` | Signals in a problem, and lookalikes that need another tool | Study it most carefully |
| Numbered sections | The idea from zero, with examples | Trace the examples on paper |
| `Solved problems` | Problems `P1`, `P2` and so on, usually from easier to harder | Try each one before you read the solution |
| `Common pitfalls` | Typical mistakes and their fixes | Check your own code against them |
| `Practice list` | More problems, each with a one-line hint | Solve them alone |
| `Interview questions` | Questions with hidden answers | Answer out loud, then click to open |

### Inside a solved problem

The heading gives the title, the LeetCode number and link, and the difficulty (`Easy`, `Medium`, `Hard` or `Advanced`). `Classic` in place of the number means a textbook problem that is not taken from LeetCode. Only a `Classic` problem can be `Advanced`. `Premium` means that LeetCode asks for a paid account.

The parts come in this order. Some problems skip the optional ones.

| Part | Question it answers |
|---|---|
| **Problem**, **Example** | What is asked? |
| **Pattern** | Which technique? |
| **How to recognize it** | Which clues in the problem point to it? |
| **Brute force** (optional) | What is the obvious slow way, and what does it cost? |
| **Key idea** | What is the one insight? |
| **Dry run** (optional) | What happens step by step on a small input? |
| Code | A complete program with tests |
| **Complexity** | How much time and memory, and why? |
| **Edge cases**, **Follow-up** (optional) | Which unusual inputs break code? What may the interviewer ask next? |

## 4. How to study a chapter

Reading a solution feels like learning. But in the interview you must produce it yourself, so practise producing it.

1. **Check "Read first".** If those topics are new to you, study them before this one.
2. **Read** `Quick revision`, `How to recognize it` and the numbered sections. Do each dry run on paper, and cover the next row while you work it out.
3. **For each solved problem, read only the problem and the example.** Cover the rest. The `Pattern` line comes right after the example, so scroll slowly.
4. **Say the brute force and your guess** for the pattern. Say which words made you guess it.
5. **Try to code it**, with a timer (for example 20 minutes).
6. **If you are stuck, open one hint at a time:** first `Pattern` and `How to recognize it`, then `Key idea`, then the dry run, then the code. After each hint, try again.
7. **If you read the code, close it** and write it again from an empty file. Then run the tests.
8. **Do `Common pitfalls`, some of the `Practice list`, and the `Interview questions`.**
9. **Write each problem in your review log** (section 6).

A long chapter does not need one sitting. On the first pass, study the ideas and the first several problems. Come back for the harder ones.

Inside a chapter you already know the pattern, because the chapter title tells you. A real interview does not. So after a few chapters, add **mixed practice**: the recognition drills and the mock sets.

## 5. How to run the code

Each C++ block that has a `main()` function is a complete program. Most test themselves with `assert`, which stops the program when a condition is false. Use the program below to check your setup. It solves [LeetCode 3, Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/): find the length of the longest piece of a string, with no gaps, in which no character repeats. You do not need to understand it yet. It is taught in [Sliding Window: Variable Size](../05-core-patterns/05-sliding-window-variable.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        vector<int> lastSeen(256, -1);  // last index of each character, -1 means never seen
        int left = 0, best = 0;
        for (int right = 0; right < (int)s.size(); right++) {
            unsigned char c = s[right];  // unsigned, so that the index is never negative
            // max() matters: the old position may be left of the window, as in "abba"
            left = max(left, lastSeen[c] + 1);
            lastSeen[c] = right;
            best = max(best, right - left + 1);
        }
        return best;
    }
};

int main() {
    Solution solution;
    assert(solution.lengthOfLongestSubstring("abcabcbb") == 3);  // "abc"
    assert(solution.lengthOfLongestSubstring("") == 0);          // empty input
    assert(solution.lengthOfLongestSubstring("abba") == 2);      // left must not move back
    cout << "All tests passed\n";
}
```

Save it as `main.cpp`. In PowerShell on Windows, compile and run it:

```text
g++ -std=c++17 -O2 -Wall -Wextra -o main.exe main.cpp
.\main.exe
```

You should see `All tests passed`. If an `assert` fails, the program stops and prints the file and the line. If you do not have `g++` yet, follow the setup section of [C++ and the STL for Problem Solving](04-cpp-stl-for-problem-solving.md).

- `#include <bits/stdc++.h>` belongs to the GCC compiler. Other compilers may not have it.
- Recent GCC versions, such as GCC 16, do not give you `assert` through that header. That is why `#include <cassert>` is there.
- To submit on LeetCode, paste the class and any helper code it needs. Leave out the includes, `main()`, and types that LeetCode already defines for you, such as `ListNode`.
- Experiment. Add your own `assert`, or break a line on purpose and find which test catches it.

### The scripts in `tools`

They need Node.js (a program that runs JavaScript). `verify.mjs` also needs `g++`. Run them from the top folder of the repository.

| Command | What it does |
|---|---|
| `node tools/verify.mjs 05-core-patterns` | Checks the notes in one folder, and compiles and runs their C++ blocks. You can also name one file, or nothing for everything |
| `node tools/verify.mjs --export --lint-only 05-core-patterns` | Copies each runnable program into its own file under `code/`, without compiling |
| `node tools/lc.mjs 3 76` | Shows LeetCode problems by number |
| `node tools/lc.mjs --search "window"` | Finds LeetCode problems by words in the title |
| `node tools/lc.mjs --tag "Trie" --free` | Lists free problems with one topic tag |
| `node tools/build-index.mjs` | Rebuilds the `index` files and the README checklist, and keeps your ticks |

`lc.mjs` reads a stored table of problems, so it may be out of date, for example about which problems are Premium. To learn whether this guide **solves** a problem, use the [number index](../index/by-leetcode-number.md).

## 6. How to review with spaced repetition

You forget most things that you see only once. **Spaced repetition** means that you review something several times, with a longer gap each time. Think of a path through tall grass. At first you must walk it again soon, or it disappears. Later it stays for a long time.

### The rule

- Use these gaps, in days: **1, 3, 7, 14, 30**.
- After you learn a problem, review it 1 day later.
- **Pass:** wait for the next, longer gap.
- **Fail:** go back to the gap of 1 day.
- Pass the 30-day review, and the problem is done.

What counts as a pass depends on the kind of review (see below). These gaps are a simple starting point, not a law. Shorten them if your interview is close.

### Example: one problem over time

Day 0 is the day you first study LeetCode 3.

| Review on | Result | Next gap | Next review |
|---|---|---|---|
| (day 0, first study) | | 1 | day 1 |
| day 1 | pass | 3 | day 4 |
| day 4 | pass | 7 | day 11 |
| day 11 | **fail:** forgot `max()`, so `"abba"` gave 3 | 1 | day 12 |
| day 12 | pass | 3 | day 15 |
| day 15 | pass | 7 | day 22 |
| day 22 | pass | 14 | day 36 |
| day 36 | pass | 30 | day 66 |
| day 66 | pass | none | done |

### Two kinds of review

| Kind | What you do | You pass when | Use it for |
|---|---|---|---|
| Quick | Read the problem. Say the pattern, the clue, the key idea and the complexity. No code | All four are right, with no help | Problems whose code you know well |
| Full | Write the code from an empty file and run the tests. Say why it works | The tests pass and your reason is right, with no help | Problems you failed, and `T1` problems with tricky code |

### The review log

Keep one line for each problem. The most useful column is the clue, because it is what you must see next time.

| Problem | Pattern | Clue or mistake | Result | Next review |
|---|---|---|---|---|
| LeetCode 3 | Variable sliding window | "longest substring", no repeats. Keep `max()` | fail on day 11 | day 12 |

Start each study day with the reviews that are due, then learn new material. If too many are due, do `T1` first and use quick reviews. To review a whole chapter, reread its `Quick revision` and answer its interview questions out loud.

## 7. How to track progress

The end of the [README](../README.md) has a checklist of all chapters, with the priority and the number of solved problems. In the Markdown source, change `[ ]` to `[x]` to tick a box.

**Tick a chapter only when you can solve its problems and answer its questions without looking.** "I have read it" is not enough.

`node tools/build-index.mjs` writes the checklist again and keeps the boxes you ticked.

If you want to add notes, keep a copy outside the repository, or as a `.txt` file, so that `verify.mjs` does not check it as a chapter.

```text
- [x] Prefix Sums        T1   done
- [ ] Merge Intervals    T1   read, 7 of 12 solved without help
- [ ] Segment Tree       T2   not started
```

The practice lists inside the chapters have boxes too. You can track them in the same way.

## Common pitfalls

1. **Reading solutions without trying.** You recognize the code, but you cannot write it. Try first, even for a few minutes.
2. **Looking at the `Pattern` line at once.** Then you never practise recognition. Guess before you look.
3. **Learning code by heart without the reason.** A small change in the problem breaks it. Be able to say why each step is safe.
4. **Only learning new things.** Old topics fade. Do the due reviews first.
5. **Studying `T3` topics while `T1` topics are weak.** Interviews ask `T1` topics much more often.
6. **Practising in silence.** In an interview you must talk. Say your thoughts out loud while you practise.

Now choose your plan in [Study Plans](02-study-plans.md).
