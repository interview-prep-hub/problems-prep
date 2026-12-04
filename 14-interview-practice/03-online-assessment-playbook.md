# Online Assessment Playbook

> **Level:** Intermediate · **Priority:** T1 · **Time:** 90 min · **Read first:** [Reading every input format](../00-start-here/04-cpp-stl-for-problem-solving.md#14-reading-every-input-format) · **Next:** [Mock Interview Sets](04-mock-interview-sets.md)

An **online assessment** (OA) is a timed test on a website. A program called the **judge** runs your code on test inputs and checks the results. This chapter shows how to read the input, spend the time, collect partial credit, find bugs with no IDE, and handle tasks that grow level by level.

## Quick revision

- Read the invitation first: duration, number of tasks, language, allowed help and monitoring rules.
- Two code styles: **complete a function** (input arrives as parameters) or **full program** (you read standard input and print to standard output).
- In a full program, write `solve(istream&, ostream&)`. The judge gets `cin` and `cout`. Your tests get strings.
- Print exactly what the statement asks for. No prompts such as "Enter n:".
- Send debug text to `cerr`, not `cout`. Remove it before the final submit.
- Read all tasks first, if the test lets you. Start with the one you are most sure of, and give each task a time limit.
- Before you submit a task, check whether the site lets you change it afterwards. Some lock it.
- Where points come per test, a correct slow solution beats a fast unfinished one.
- Read the limits on n. They tell you which complexity is fast enough.
- **Samples pass, hidden tests fail:** check overflow, the smallest input, duplicates, negative values, state left from the last test case and output format.
- Reset all state for every test case.
- In a multi-level task, keep each rule in one place, and run the old tests after every change.
- Keep the given method names, parameters and return types. The tests call them.

## 1. How online assessments work

The usual flow is short. You open a link, the timer starts, you write code in the browser, you run it on the examples, and you submit.

| Word | Meaning |
|---|---|
| Sample test | A test that you can see, with its input and expected output |
| Hidden test | A test that you cannot see. It may check edge cases or large sizes |
| Wrong Answer (WA) | Your output differs from the expected output |
| Time Limit Exceeded (TLE) | Your program ran too long |
| Runtime Error (RE) | Your program crashed |
| Memory Limit Exceeded (MLE) | Your program used too much memory |
| Compile error | The code did not build, so no test could run |

### The two code styles

```text
Function style                       Full program style
--------------                       ------------------
The page shows an empty function.    The editor is empty,
You fill in the body.                or has an almost empty main.
Input arrives as parameters.         You read it from standard input.
You return the answer.               You print the answer.
```

Look at the starting code before you type. If it already has a `main` that reads the input, usually you only fill in the function.

### The platforms

These notes describe public information at the time of writing. Platforms change, and each company chooses its own settings. Your invitation and the test's instruction page are the final word.

| Platform | What a coding task looks like | What to know |
|---|---|---|
| HackerRank | A function to complete, or a full program | There are sample tests and hidden tests. Points depend on the tests you pass, and tests can have different weights. Some tests let you run your own input |
| Codility | Usually a function named `solution` | You can run the example and add your own test cases. A task's score comes from the tests you pass. **Correctness** tests check results and corner cases. Some tasks also have **performance** tests with large inputs. You can usually switch between tasks, but a submitted task cannot be changed |
| CodeSignal, Industry Coding Assessment | One small project in 4 levels, at most 90 minutes | Later levels add operations, and the earlier ones must keep working. You are not necessarily expected to finish. Candidates report that a level opens only after the one before it passes |
| A company's own site, or a shared editor | It varies | Ask how it is scored, and whether you can run code |

CodeSignal also has other kinds of tests, for example with several separate questions. Do not assume the format from the site's name.

### Before you press start

- Take the platform's practice test, if there is one. Learn the Run and Submit buttons while no score is at stake.
- Find out which C++ version the editor uses. The code in this guide needs C++17.
- Learn the rules. A test may record tab switches, pasting, your screen or your camera. Use only the help that the rules allow.
- Check your power and internet. Do not assume that the timer pauses when you disconnect.
- Keep paper and a pen ready, if the rules allow them.

## 2. Reading input in C++

Only full program tasks need this. Put the reading and the logic in `solve(istream& in, ostream& out)`. An `istream` is anything you can read from, and an `ostream` is anything you can print to. So the same function works with `cin` on the judge and with a string in your test.

[Reading every input format](../00-start-here/04-cpp-stl-for-problem-solving.md#14-reading-every-input-format) has tested code for the most common shapes:

| The input looks like | Read it with |
|---|---|
| A count n, then n numbers | `in >> n`, then a loop |
| t test cases | A loop that runs t times, with fresh variables inside |
| Numbers with no count | `while (in >> value)` |
| Rows and columns, then a grid of numbers | Two nested loops |
| A grid of characters with no spaces | `in >> row` for each `string row` |
| A number of nodes and edges, then edges | An adjacency list. Subtract 1 if nodes are numbered from 1 |
| A count, then lines that contain spaces | `in >> n >> ws`, then `getline` |
| Comma-separated values | `getline(stream, part, ',')` |
| Whole lines until the end | `while (getline(in, line))` |

Here are more shapes that you may meet.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// One line with an unknown number of integers, such as "4 8 15". The next line stays unread.
// If you used >> just before, first call getline once to finish that earlier line.
vector<long long> readNumberLine(istream& in) {
    string line;
    getline(in, line);
    stringstream stream(line);
    vector<long long> values;
    long long value;
    while (stream >> value) values.push_back(value);
    return values;
}

// A flat list of integers written as "[4,-8,15]". Not for nested lists or decimals.
vector<long long> readBracketList(istream& in) {
    string line;
    getline(in, line);
    for (char& c : line) {
        if (c != '-' && !isdigit((unsigned char)c)) c = ' ';  // brackets and commas become spaces
    }
    istringstream cleaned(line);
    return readNumberLine(cleaned);
}

// A count q, then q commands: "ADD x", "UNDO" or "SUM". The word decides what follows it.
vector<long long> runCommands(istream& in) {
    int q;
    in >> q;
    vector<long long> added, answers;
    long long total = 0;
    while (q--) {
        string command;
        in >> command;
        if (command == "ADD") {
            long long x;
            in >> x;
            added.push_back(x);
            total += x;
        } else if (command == "UNDO") {
            if (!added.empty()) {  // here, an UNDO with nothing to undo is ignored
                total -= added.back();
                added.pop_back();
            }
        } else {  // "SUM"
            answers.push_back(total);
        }
    }
    return answers;
}

// Pairs until the line "0 0", which is a stop mark and not data.
int countPairs(istream& in) {
    int a, b, pairs = 0;
    while (in >> a >> b && !(a == 0 && b == 0)) pairs++;
    return pairs;
}

// n nodes numbered from 1, then m undirected edges "u v weight".
vector<vector<pair<int, long long>>> readWeightedGraph(istream& in) {
    int n, m;
    in >> n >> m;
    vector<vector<pair<int, long long>>> graph(n);
    while (m--) {
        int u, v;
        long long weight;
        in >> u >> v >> weight;
        graph[u - 1].push_back({v - 1, weight});
        graph[v - 1].push_back({u - 1, weight});
    }
    return graph;
}

// A time such as "09:45", returned as minutes since midnight.
int readClock(istream& in) {
    int hours, minutes;
    char colon;
    in >> hours >> colon >> minutes;
    return hours * 60 + minutes;
}

// Output: spaces only between the items, then one line end.
void printList(ostream& out, const vector<long long>& values) {
    for (int i = 0; i < (int)values.size(); i++) {
        if (i > 0) out << ' ';
        out << values[i];
    }
    out << '\n';
}

// Output: two digits after the point. count must be positive.
void printAverage(ostream& out, long long total, int count) {
    out << fixed << setprecision(2) << (double)total / count << '\n';
}

int main() {
    istringstream numbers("4 8 15\n99\n");
    assert(readNumberLine(numbers) == vector<long long>({4, 8, 15}));
    assert(readNumberLine(numbers) == vector<long long>({99}));
    assert(readNumberLine(numbers).empty());  // end of input

    istringstream brackets("[4,-8,15]\n[]\n");
    assert(readBracketList(brackets) == vector<long long>({4, -8, 15}));
    assert(readBracketList(brackets).empty());

    istringstream commands("6\nUNDO\nADD 5\nADD 7\nSUM\nUNDO\nSUM\n");
    assert(runCommands(commands) == vector<long long>({12, 5}));

    istringstream pairs("1 2\n0 3\n0 0\n9 9\n");
    assert(countPairs(pairs) == 2);  // "0 3" is data, and nothing after "0 0" counts

    istringstream edges("3 1\n1 3 40\n");
    auto graph = readWeightedGraph(edges);
    assert(graph[2][0].first == 0 && graph[2][0].second == 40);
    assert(graph[1].empty());

    istringstream times("09:45 00:00");
    assert(readClock(times) == 585);
    assert(readClock(times) == 0);

    ostringstream out;
    printList(out, {3, 1, 2});
    printList(out, {});
    printAverage(out, 7, 4);
    assert(out.str() == "3 1 2\n\n1.75\n");
    cout << "All tests passed\n";
}
```

Before you submit, read the output section of the statement again. A strict judge treats `YES` and `Yes` as different answers, and also `2.5` and `2.50`. For large input, add the two [fast input and output](../00-start-here/04-cpp-stl-for-problem-solving.md#13-fast-input-and-output) lines.

## 3. Time strategy

An OA usually has no person to give you hints, so you must manage the clock yourself.

1. **Read every task first.** Note the points, if shown. The easiest task may be near the end.
2. **Check the rules of movement.** Some tests have timed sections that you cannot reopen.
3. **Start with the task you are most sure of.** It secures points early. In a leveled test, you must start at Level 1.
4. **Give each task a time limit** before you start it, and write it down.
5. **At the limit, leave working code** in the editor and move on. Come back if time remains. Submit early only if you may submit again, because some sites lock a submitted task.
6. **Keep the last minutes for checking.** Make sure that every task is submitted. Do not start a rewrite there.

Example plans, in minutes. Treat them as a starting point, and move time toward the tasks with more points.

| Stage | 60 min, 2 tasks | 90 min, 3 tasks | 70 min, 4 tasks |
|---|---|---|---|
| Read all tasks | 4 | 5 | 5 |
| Task 1 (easiest) | 18 | 15 | 7 |
| Task 2 | 30 | 30 | 10 |
| Task 3 | | 30 | 22 |
| Task 4 | | | 20 |
| Final check | 8 | 10 | 6 |

For 4 levels in 90 minutes, the early levels must go fast, because later levels are harder. One possible plan is to finish Level 1 by minute 10 and Level 2 by minute 30. The rest is for Levels 3 and 4.

For multiple choice questions, divide the time by the number of questions, and skip a slow one if you can return to it. Check for negative marking before you guess.

When you have no idea, use the list in [What to do when stuck](../00-start-here/05-how-to-solve-any-problem.md#what-to-do-when-stuck). It is written for a live interview, so skip the steps that need an interviewer.

## 4. Partial credit

Many tests give points for each hidden test that passes. Some give all or nothing. If the instructions do not say, work as if partial credit exists.

Build the answer in this order:

1. **Correct on the samples.**
2. **Correct on the smallest inputs:** empty (if allowed), one element, no valid answer.
3. **Correct on everything small**, even if slow. This is often the brute force.
4. **Fast on large input.**

Keep the working version in a comment before you try to make it faster. If the new idea fails, you can restore it quickly.

The limits show how large n can be. [The master table](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md#2-the-master-table) links each size of n to a complexity that fits.

| Your situation with 10 minutes left | What to do |
|---|---|
| You know only the O(n^2) way, and n is up to 10^5 | Submit it. It can still pass the smaller tests |
| The fast idea works except in one special case | Keep this version safe, and submit it now only if you may submit again. Then handle the case |
| You can solve only a special case, such as all values positive | Write that, and return some value for the rest, without crashing |
| The code does not compile | Fix this first. Remove the unfinished part |
| The idea is clear but not coded | Write it in a short comment at the top. A person may read your code later |

Do not print the sample answers as fixed text. Hidden tests use other inputs, and a person who reads your code will see the trick.

## 5. Common question types

### Pakistani software houses

There is no official list, and each company is different. The table is only a starting guess from commonly reported experience. Ask the recruiter what the test contains, and ask someone who took it recently.

| Part of the test | Typical content | Where to prepare |
|---|---|---|
| Multiple choice: code output | "What does this print?" with loops and recursion | [Trace a loop by hand](../00-start-here/06-logic-building-warm-ups.md#1-how-to-trace-a-loop-by-hand), [Recursion](../06-recursion-backtracking-greedy/01-recursion-from-zero.md) |
| Multiple choice: data structures | Which structure fits, and what it costs | [Big-O](../00-start-here/03-big-o-from-zero.md), [C++ and the STL](../00-start-here/04-cpp-stl-for-problem-solving.md) |
| Multiple choice: theory | Object-oriented programming (OOP), databases, operating systems, networks | Mostly outside this guide. Revise your university notes |
| SQL | Write queries with joins and grouping | Outside this guide. Practice it separately |
| Warm-up coding | Star patterns, primes, palindromes, second largest, character counts | [Logic Building Warm-Ups](../00-start-here/06-logic-building-warm-ups.md) |
| Easy and Medium coding | Strings, arrays, sorting, stacks, linked lists | [Arrays](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Strings](../02-arrays-strings-hashing/02-strings-from-zero.md), [Sorting](../04-sorting-searching/05-custom-sorting.md), [Stacks](../03-linked-lists-stacks-queues/05-stack-from-zero.md), [Linked lists](../03-linked-lists-stacks-queues/01-singly-linked-list.md) |

[Online Assessment Tasks Mapped](09-online-assessment-tasks-mapped.md) maps common practice tasks, warm-ups included, to the chapters that solve them.

### International companies

| Task type | Words that give it away | Where to prepare |
|---|---|---|
| Counting and lookup | "how many pairs", "first repeated" | [Hashing patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) |
| Records and logs | "each line has the format", "for each user" | [Parsing and logs](../02-arrays-strings-hashing/07-string-parsing-and-log-processing.md) |
| Rules to follow | "after each turn", "the robot moves" | [Simulation](../02-arrays-strings-hashing/06-simulation-and-enumeration.md) |
| Parts of an array or string | "contiguous", "longest substring" | [Sliding window](../05-core-patterns/05-sliding-window-variable.md), [Prefix sums](../05-core-patterns/06-prefix-sums.md) |
| Best few, again and again | "k largest", "most frequent", "always take the smallest" | [Top K with heaps](../05-core-patterns/14-top-k-and-heaps.md) |
| Nesting and nearest bigger | "valid brackets", "next greater" | [Stack basics](../03-linked-lists-stacks-queues/05-stack-from-zero.md), [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) |
| Trees and hierarchies | "root", "depth", "level by level" | [Tree DFS](../07-trees/03-tree-dfs-problems.md), [Tree BFS](../07-trees/04-tree-bfs-problems.md) |
| Time ranges | "meetings", "overlap" | [Merge intervals](../05-core-patterns/09-merge-intervals.md), [Sweep line](../05-core-patterns/07-difference-array-and-sweep-line.md) |
| Smallest value that works | "minimum capacity so that" | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) |
| Maze or network | "fewest moves", "connected" | [BFS and DFS](../08-graphs/02-bfs-and-dfs.md), [Grid graphs](../08-graphs/03-grid-graphs.md) |
| Choices with a best total or a count | "number of ways", "maximum profit" | [Dynamic programming](../09-dynamic-programming/01-dp-from-zero.md), [Greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) |
| A system built from operations | "implement the following" | [P2](#p2-progressive-task-a-product-catalog-in-four-levels-classic-medium), [System-style design](../13-design-problems/05-system-style-design.md) |

### Name the type in two minutes

1. **What do you print or return?** A count, a best value, a yes or no, a list, or the results of many operations.
2. **How large is n?** This removes the approaches that are too slow.
3. **Which words stand out?** Look them up in the [Keyword Dictionary](../01-pattern-recognition/05-keyword-dictionary.md).
4. **Is the hard part the many rules, and not a clever idea?** Then it is parsing or simulation. Go slowly, and test each rule.

[How to Recognize Any Problem](../01-pattern-recognition/01-how-to-recognize-any-problem.md) gives the full method.

## 6. Debugging without an IDE

An **IDE** is an editor with tools such as a debugger, which runs code one line at a time. A test editor may give you only a Run button and the output. So you must make the program tell you what it does.

| What happens | First move |
|---|---|
| Compile error | Read the **first** error only. See [common errors](../00-start-here/04-cpp-stl-for-problem-solving.md#15-common-errors-and-what-they-mean) |
| A sample gives a wrong answer | Print the variables inside the loop, and compare with your trace on paper |
| Runtime error | Check empty containers, indexes such as `i + 1`, division by zero and very deep recursion. Use `.at(i)` for a while |
| Time limit | Compare n with your complexity. Look for large copies and loops that never end |
| Only hidden tests fail | Use the second table below |

**Where to print.** `cout` is standard output, which holds your answer. `cerr` is a second stream, meant for messages. On HackerRank, debug text on `cout` in a full program task is mixed into your answer, and the test can fail. Codility's code template mentions `cout` for debugging. Using `cerr`, and deleting those lines at the end, is a safe habit.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Prints "label: a b c". By default it writes to cerr, so the answer on cout stays clean.
// Each item must work with <<. So it does not work for a map, whose items are pairs.
template <class Container>
void show(const string& label, const Container& items, ostream& log = cerr) {
    log << label << ':';
    for (const auto& item : items) log << ' ' << item;
    log << '\n';
}

int main() {
    ostringstream log;  // a string stream, so that this test can read the text back
    show("window", vector<int>{4, -1, 7}, log);
    show("seen", set<string>{"b", "a"}, log);
    show("empty", vector<int>{}, log);
    assert(log.str() == "window: 4 -1 7\nseen: a b\nempty:\n");
    show("this line goes to cerr", vector<int>{1});
    cout << "All tests passed\n";
}
```

**Find the bug, step by step:**

1. Make the failing input as small as you can. Run it as custom input, if the test allows that.
2. Write by hand what each variable should be.
3. Print the real values. The first difference is at or near the bug.
4. Fix that cause. Do not change `<` to `<=` at random.
5. Run all samples again.

**Samples pass, hidden tests fail:**

| Check | Typical mistake |
|---|---|
| Large values | A sum or product in `int`. Use `long long` |
| Smallest input | With `n = 0` or `n = 1`, the code reads `v[0]` or `v[1]` that does not exist |
| Several test cases | A map, counter or answer is not reset |
| Duplicates and ties | The tie rule in the statement was skipped |
| Negative values and zero | A maximum that starts at 0 |
| Graphs | A graph in separate parts, or nodes counted from 1 |
| Output | Extra text, wrong letter case, wrong number of decimals |

More help is in [Common Bugs and How to Find Them](06-common-bugs-in-cpp.md). To test your code against a brute force on random inputs, see [Edge Cases and Testing Checklist](05-edge-cases-and-testing-checklist.md).

## 7. Solved problems

P1 is a full program task from start to finish. P2 is a task that grows in levels.

### P1. Contest scoreboard from standard input (Classic, Medium)

**Problem:** The first input line is n. Each of the next n lines is `minute team problem verdict`, in time order, where the verdict is `OK` or `FAIL`. For each team that appears, print `team solved penalty`: more solved problems first, then smaller penalty, then team name in dictionary order.

The rules: only the first `OK` of a team on a problem counts. It adds its minute to the penalty, plus 20 for each earlier `FAIL` of that team on that problem. Later lines for the same team and problem are ignored. Limits: 0 <= n <= 100,000, 0 <= minute <= 10^9, and names have 1 to 20 characters with no spaces.

**Example:**

```text
Input                  Output
7                      red 2 62
5 red A FAIL           blue 1 9
9 blue A OK            green 0 0
12 red A OK
15 red A FAIL
20 blue B FAIL
30 red B OK
41 green C FAIL
```

`red` gets 12 + 20 for problem A and 30 for problem B, which is 62. `green` solved nothing, but it still appears.

**Pattern:** String parsing, Group by key, Sorting with custom order

**How to recognize it:** "Each line is" means parsing. "For each team" means grouping with a map. "First ... then ... then" means a sort with several rules. No clever algorithm is hidden here. The risk is a missed rule.

**Brute force:** First read all lines. Then, for each team, scan all n lines again. With t teams that is O(t * n) line visits, which is 10^10 when t and n are both 100,000.

**Key idea:** Make one pass. For each pair of team and problem, remember two facts: the number of failures, and whether it is solved. Sort the team totals at the end.

**Dry run:** Each team cell shows `solved, penalty`. An empty cell means the team has not appeared yet.

| Line | What happens | red | blue | green |
|---|---|---|---|---|
| `5 red A FAIL` | red has 1 failure on A | 0, 0 | | |
| `9 blue A OK` | blue adds 9 | 0, 0 | 1, 9 | |
| `12 red A OK` | red adds 12 + 20 * 1 = 32 | 1, 32 | 1, 9 | |
| `15 red A FAIL` | A is already solved: ignored | 1, 32 | 1, 9 | |
| `20 blue B FAIL` | blue has 1 failure on B, no penalty yet | 1, 32 | 1, 9 | |
| `30 red B OK` | red adds 30 | 2, 62 | 1, 9 | |
| `41 green C FAIL` | green now exists | 2, 62 | 1, 9 | 0, 0 |

**The order of work for a full program task:**

1. Study the input format: which value comes first, and what ends the input.
2. Read the limits. A penalty can reach about 100,000 times 10^9, so it needs `long long`.
3. Study the output format: order, separators and special cases.
4. Write `solve`, then test it with the sample as a string.
5. Add the edge cases: no lines, a tie, a large value, a second `OK`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ProblemState {
    int fails = 0;
    bool solved = false;
};

struct Team {
    int solved = 0;
    long long penalty = 0;
    unordered_map<string, ProblemState> problems;
};

struct Row {
    string name;
    int solved;
    long long penalty;
};

void solve(istream& in, ostream& out) {
    int n = 0;
    in >> n;
    unordered_map<string, Team> teams;
    for (int i = 0; i < n; i++) {
        long long minute;
        string name, problem, verdict;
        in >> minute >> name >> problem >> verdict;
        Team& team = teams[name];  // [] creates the team, even if it never solves anything
        ProblemState& state = team.problems[problem];
        if (state.solved) continue;  // nothing after the first OK counts
        if (verdict == "OK") {
            state.solved = true;
            team.solved++;
            team.penalty += minute + 20LL * state.fails;
        } else {
            state.fails++;  // costs points only if this problem is solved later
        }
    }

    vector<Row> rows;
    for (const auto& [name, team] : teams) rows.push_back({name, team.solved, team.penalty});
    sort(rows.begin(), rows.end(), [](const Row& a, const Row& b) {
        if (a.solved != b.solved) return a.solved > b.solved;
        if (a.penalty != b.penalty) return a.penalty < b.penalty;
        return a.name < b.name;
    });
    for (const Row& row : rows) out << row.name << ' ' << row.solved << ' ' << row.penalty << '\n';
}

// On the judge, main holds exactly the three lines of this function.
void runOnJudge() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    solve(cin, cout);
}

string run(const string& input) {
    istringstream in(input);
    ostringstream out;
    solve(in, out);
    return out.str();
}

int main() {
    assert(run("7\n5 red A FAIL\n9 blue A OK\n12 red A OK\n15 red A FAIL\n"
               "20 blue B FAIL\n30 red B OK\n41 green C FAIL\n") ==
           "red 2 62\nblue 1 9\ngreen 0 0\n");
    assert(run("0\n") == "");                                            // no lines, no teams
    assert(run("2\n7 zed A OK\n7 amy B OK\n") == "amy 1 7\nzed 1 7\n");  // full tie: by name
    assert(run("3\n1 bo A FAIL\n2 bo A OK\n3 al A OK\n") == "al 1 3\nbo 1 22\n");
    assert(run("2\n4 x A OK\n6 x A OK\n") == "x 1 4\n");                 // second OK is ignored
    assert(run("3\n1000000000 x A OK\n1000000000 x B OK\n1000000000 x C OK\n") ==
           "x 3 3000000000\n");                                          // does not fit in int
    cout << "All tests passed\n";
}
```

**Complexity:** With n lines and t teams, O(n + t log t) time on average: each line does a fixed number of hash operations on short names, and then the teams are sorted. O(n) space, because every line can add a new team or problem.

**Edge cases:** no lines, a team with only failures, equal results, a repeated `OK`, large penalties.

**Follow-up:** "The lines are not in time order." Store them, use `stable_sort` by minute so that lines with equal minutes keep their input order, and then process them. Time becomes O(n log n).

### P2. Progressive task: a product catalog in four levels (Classic, Medium)

**Problem:** Build a class that stores products, each with a unique name and a price. You get the rules one level at a time, and every earlier level must keep working.

| Level | New operations and rules |
|---|---|
| 1 | `add(name, price)` returns false if the name exists, otherwise it adds and returns true. `getPrice(name)` returns -1 if the name is missing. `remove(name)` returns false if it is missing, otherwise it removes and returns true |
| 2 | `top(prefix)` returns up to 3 names that start with the prefix: higher price first, then name in dictionary order |
| 3 | `addAt`, `getPriceAt`, `removeAt` and `topAt` take a time first. `addAt` may take a lifetime `ttl` (time to live). A product added at time t is alive while the time is less than t + ttl. An expired product counts as missing |
| 4 | `backupAt(time)` saves the live products and returns how many. `restoreAt(time, backupTime)` replaces the store with the latest backup made at or before `backupTime`. Each product keeps the lifetime it had left at the backup. It returns true, or false with no change if there is no such backup. A second backup at the same time replaces the first |

Limits: names have at most 20 characters. Prices and times are from 0 to 10^12, and `ttl` is from 1 to 10^12. In the timed methods, the time never goes down from one call to the next. One test uses either the untimed methods or the timed ones, never both.

**Example:**

```text
addAt(1, "pen", 50)          true     no ttl: lives forever
addAt(2, "pencil", 30, 10)   true     alive while time < 12
topAt(3, "pen")              pen, pencil
backupAt(5)                  2        pencil has 7 time units left
removeAt(6, "pen")           true
getPriceAt(12, "pencil")     -1       expired
restoreAt(20, 5)             true     pencil now lives while time < 27
getPriceAt(26, "pencil")     30
getPriceAt(27, "pencil")     -1
```

**Pattern:** Design: data structure, Simulation

**How to recognize it:** The task is a list of operations with exact rules, and later levels reuse the same objects. Typical additions are search and ranking, time and expiry, or history such as backup and rollback.

**Brute force:** Copy each old method into a new timed method, and keep both copies. It works at first. Then a fix reaches one copy and misses the other, and some tests break.

**Key idea:** Keep one version of each rule. Store a `struct` from the start, so that a new fact is a new field. Answer "is it alive?" in one function. Make each old method a one-line call to the timed method.

#### Level 1: start small, but leave room

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Catalog {
    struct Product {  // a struct with one field today: later levels can add more
        long long price;
    };
    map<string, Product> products;  // sorted by name

public:
    bool add(const string& name, long long price) {
        return products.insert({name, {price}}).second;  // insert never overwrites
    }
    long long getPrice(const string& name) const {
        auto it = products.find(name);  // not [], which would create the product
        return it == products.end() ? -1 : it->second.price;
    }
    bool remove(const string& name) { return products.erase(name) > 0; }
};

int main() {
    Catalog catalog;
    assert(catalog.getPrice("pen") == -1);
    assert(!catalog.remove("pen"));
    assert(catalog.add("pen", 50));
    assert(!catalog.add("pen", 70));        // the name exists
    assert(catalog.getPrice("pen") == 50);  // and the price did not change
    assert(catalog.remove("pen"));
    assert(catalog.add("pen", 0));
    assert(catalog.getPrice("pen") == 0);  // price 0 is not "missing"
    cout << "All tests passed\n";
}
```

#### Levels 2 to 4: what changes

| Level | Change to the code | What stays |
|---|---|---|
| 2 | Add `top`. In a sorted map, all names with one prefix are neighbors, and `lower_bound(prefix)` finds the first | All of Level 1 |
| 3 | Add the field `expiresAt` and the function `findAlive`. The logic moves into the timed methods | The old methods keep their names, and call the new ones with time 0 |
| 4 | Add a map from backup time to a saved copy. The copy stores **time left**, not the expiry time | The store and all earlier methods |

**Dry run** of the example. Each entry is `name: expiresAt`, where `inf` means forever.

| Call | Store after the call | Backup made at time 5 (time left) |
|---|---|---|
| `addAt(1, pen)` | pen: inf | none |
| `addAt(2, pencil, ttl 10)` | pen: inf, pencil: 12 | none |
| `backupAt(5)` | no change | pen: inf, pencil: 7 |
| `removeAt(6, pen)` | pencil: 12 | pen: inf, pencil: 7 |
| `getPriceAt(12, pencil)` | no change. 12 < 12 is false, so it is expired | pen: inf, pencil: 7 |
| `restoreAt(20, 5)` | pen: inf, pencil: 20 + 7 = 27 | no change, so it can be used again |

The final program has all four levels:

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Catalog {
    static constexpr long long kForever = LLONG_MAX;
    struct Product {
        long long price;
        long long expiresAt;  // in a backup, this field holds the time left instead
    };
    map<string, Product> products;
    map<long long, map<string, Product>> backups;  // key: the time of the backup

    static bool alive(const Product& product, long long time) { return time < product.expiresAt; }

    // The product if it exists and is alive, otherwise nullptr.
    const Product* findAlive(long long time, const string& name) const {
        auto it = products.find(name);
        if (it == products.end() || !alive(it->second, time)) return nullptr;
        return &it->second;
    }

public:
    bool addAt(long long time, const string& name, long long price, long long ttl = kForever) {
        if (findAlive(time, name)) return false;
        long long expiresAt = ttl == kForever ? kForever : time + ttl;
        products[name] = {price, expiresAt};  // may replace an expired product
        return true;
    }
    long long getPriceAt(long long time, const string& name) const {
        const Product* product = findAlive(time, name);
        return product ? product->price : -1;
    }
    bool removeAt(long long time, const string& name) {
        if (!findAlive(time, name)) return false;
        products.erase(name);
        return true;
    }
    vector<string> topAt(long long time, const string& prefix) const {
        vector<pair<long long, string>> found;  // (minus price, name): sorts into the wanted order
        for (auto it = products.lower_bound(prefix);
             it != products.end() && it->first.compare(0, prefix.size(), prefix) == 0; ++it) {
            if (alive(it->second, time)) found.push_back({-it->second.price, it->first});
        }
        sort(found.begin(), found.end());
        vector<string> names;
        for (int i = 0; i < (int)found.size() && i < 3; i++) names.push_back(found[i].second);
        return names;
    }
    int backupAt(long long time) {
        map<string, Product> saved;
        for (const auto& [name, product] : products) {
            if (!alive(product, time)) continue;
            long long left = product.expiresAt == kForever ? kForever : product.expiresAt - time;
            saved[name] = {product.price, left};
        }
        int count = saved.size();
        backups[time] = move(saved);
        return count;
    }
    bool restoreAt(long long time, long long backupTime) {
        auto it = backups.upper_bound(backupTime);  // first backup that is too late
        if (it == backups.begin()) return false;
        --it;
        products = it->second;  // a copy, so the backup stays unchanged
        for (auto& [name, product] : products) {
            if (product.expiresAt != kForever) product.expiresAt += time;  // time left to expiry
        }
        return true;
    }

    // Levels 1 and 2. At time 0 nothing has expired, because every ttl is at least 1.
    bool add(const string& name, long long price) { return addAt(0, name, price); }
    long long getPrice(const string& name) const { return getPriceAt(0, name); }
    bool remove(const string& name) { return removeAt(0, name); }
    vector<string> top(const string& prefix) const { return topAt(0, prefix); }
};

void testLevels1And2() {
    Catalog c;
    assert(c.add("pen", 50) && !c.add("pen", 70));
    assert(c.getPrice("pen") == 50 && c.getPrice("ink") == -1);
    assert(c.add("pencil", 30) && c.add("paper", 50) && c.add("pad", 10) && c.add("mug", 99));
    assert(c.top("p") == vector<string>({"paper", "pen", "pencil"}));  // tie at 50: by name
    assert(c.top("pen") == vector<string>({"pen", "pencil"}));
    assert(c.top("") == vector<string>({"mug", "paper", "pen"}));      // every name matches
    assert(c.top("z").empty());
    assert(c.remove("pen") && !c.remove("pen"));
    assert(c.top("pen") == vector<string>({"pencil"}));
}

void testLevel3() {
    Catalog c;
    assert(c.addAt(1, "tea", 5, 3));
    assert(!c.addAt(2, "tea", 9));
    assert(c.getPriceAt(3, "tea") == 5);
    assert(c.getPriceAt(4, "tea") == -1);  // the first moment it is gone
    assert(!c.removeAt(4, "tea"));
    assert(c.addAt(4, "tea", 9));          // an expired name is free again
    assert(c.addAt(100, "toffee", 20, 1));
    assert(c.topAt(100, "t") == vector<string>({"toffee", "tea"}));
    assert(c.topAt(101, "t") == vector<string>({"tea"}));
}

void testLevel4() {
    Catalog c;
    assert(c.addAt(1, "pen", 50) && c.addAt(2, "pencil", 30, 10));
    assert(c.topAt(3, "pen") == vector<string>({"pen", "pencil"}));
    assert(!c.restoreAt(4, 4));  // no backup yet
    assert(c.getPriceAt(4, "pen") == 50);
    assert(c.backupAt(5) == 2);
    assert(c.removeAt(6, "pen"));
    assert(c.getPriceAt(12, "pencil") == -1);
    assert(c.backupAt(15) == 0);  // removed and expired products are not saved
    assert(c.restoreAt(20, 14));  // the latest backup at or before 14 is the one at 5
    assert(c.getPriceAt(20, "pen") == 50);
    assert(c.getPriceAt(26, "pencil") == 30);
    assert(c.getPriceAt(27, "pencil") == -1);
    assert(c.restoreAt(40, 5));  // the same backup again: 7 time units are left again
    assert(c.getPriceAt(46, "pencil") == 30 && c.getPriceAt(47, "pencil") == -1);
    assert(c.restoreAt(50, 15));  // the empty backup empties the store
    assert(c.getPriceAt(50, "pen") == -1);
}

int main() {
    testLevels1And2();  // run the old tests after every new level
    testLevel3();
    testLevel4();
    cout << "All tests passed\n";
}
```

**Complexity:** Let n be the number of stored products, including expired ones, and treat names of at most 20 characters as constant size. Add, get and remove are O(log n). `top` is O(log n + m log m), where m stored names have the prefix. With b backups, `backupAt` is O(n log n + log b): it inserts up to n products into a new map, then files that map under its time. A second backup at the same time also pays to drop the one it replaces. `restoreAt` is O(log b + s + n), where s is the size of the chosen backup: find it, copy its already sorted entries, and drop the old store. Space is O(n) plus the total size of all backups.

**Edge cases:** the exact moment of expiry, adding a name after it expired, removing an expired product, a restore before the first backup, using one backup twice.

**Follow-up:** "`top` is too slow when very many names share a prefix." Keep, for each prefix, a `set` of (minus price, name). Each add or remove then updates at most 21 sets (one for each prefix, including the empty one), and `top` reads the first 3. Expired entries must also leave the sets. So keep one more set ordered by `expiresAt`, and clear the dead entries at the start of every timed call. Doing it only in `topAt` is not enough: `addAt` could reuse an expired name while its old entries are still there. A restore must also rebuild these sets.

**How to work through a leveled task:**

- Read everything that the test shows before you type. Then build one level at a time.
- Keep the given method names, parameters and return types.
- Submit or run the tests often. Where each passed test gives points, a half-done level still counts.
- Read the failing test, if the platform shows it. It may settle an unclear rule, such as a tie or the moment of expiry.
- Spend little time on clever speed unless a test needs it. Readable code is faster to change at the next level.

## Common pitfalls

1. **Printing extra text.** `cout << "Answer: " << x;` fails when only `x` is expected. Fix: print what the output section shows, and send messages to `cerr`.
2. **The wrong code style.** You read with `cin` inside a function that already receives its input as parameters. There is nothing there for you, or you take data that the starting code needs. Fix: read the starting code first, and use the parameters.
3. **State kept between test cases.** A map declared outside the test case loop still holds old keys. Fix: declare it inside the loop, or inside the function that solves one case.
4. **`getline` right after `>>`.** It reads the rest of the number's line, which is usually empty. Fix: `in >> ws` before the first `getline`, when blank lines and leading spaces do not matter.
5. **One task takes all the time.** The other tasks get no code, so no points. Fix: set a limit before you start, and move on when it ends.
6. **No working version.** You replace a correct slow solution with a half-written fast one. Fix: keep the old code in a comment until the new one passes.
7. **Copied logic in a leveled task.** The expiry check is written in four methods, and one uses `<=`. Fix: one function holds the rule.
8. **An untested last change.** A "small cleanup" in the final minute breaks the build. Fix: after any edit, run the samples again, or do not make the edit.

## Practice list

Solve each one against a timer. To practice standard input, invent an input format for a problem, write `solve(istream&, ostream&)`, and test it with strings.

- [ ] [Fizz Buzz](https://leetcode.com/problems/fizz-buzz/) (LeetCode 412, Easy): match the output strings exactly, and test 15.
- [ ] [Unique Email Addresses](https://leetcode.com/problems/unique-email-addresses/) (LeetCode 929, Easy): clean each local name, then count with a set.
- [ ] [Reorder Data in Log Files](https://leetcode.com/problems/reorder-data-in-log-files/) (LeetCode 937, Medium): split at the first space, and keep digit logs in their order.
- [ ] [Simple Bank System](https://leetcode.com/problems/simple-bank-system/) (LeetCode 2043, Medium): check account numbers and balances in helper functions.
- [ ] [Frequency Tracker](https://leetcode.com/problems/frequency-tracker/) (LeetCode 2671, Medium): keep a second table that counts how many numbers have each frequency.
- [ ] [Design Authentication Manager](https://leetcode.com/problems/design-authentication-manager/) (LeetCode 1797, Medium): a token that expires at time t is already dead at time t.
- [ ] [Snapshot Array](https://leetcode.com/problems/snapshot-array/) (LeetCode 1146, Medium): save only the changes, not a full copy for each snapshot.
- [ ] [Invalid Transactions](https://leetcode.com/problems/invalid-transactions/) (LeetCode 1169, Medium): parse first, then compare transactions with the same name.
- [ ] [Design a Food Rating System](https://leetcode.com/problems/design-a-food-rating-system/) (LeetCode 2353, Medium): one ordered set per cuisine.
- [ ] [Design Movie Rental System](https://leetcode.com/problems/design-movie-rental-system/) (LeetCode 1912, Hard): keep an ordered set of free copies for each movie, and one set of all rented copies.

## Interview questions

<details>
<summary><strong>Q1. Your code passes the samples but fails hidden tests. What do you check?</strong></summary>

First I check the limits, for overflow and for speed. Then I try the smallest inputs, duplicates, ties, zeros and negative values. I make sure that nothing is left over from an earlier test case. Last, I compare my output format with the statement, character by character.

</details>

<details>
<summary><strong>Q2. Why do you read from an istream parameter and not from cin directly?</strong></summary>

It lets me test the same function with a string. I do not need to type the input again after each change, and I can keep several cases as asserts. On the judge I pass `cin` and `cout`.

</details>

<details>
<summary><strong>Q3. How do you design the first level when you know that more rules will come?</strong></summary>

I do not try to guess the future features. I keep the data in a `struct`, keep each rule in one function, and keep the methods short. Then a new rule is often a new field and a change in one place. I keep the old tests, so I know at once if I broke something.

</details>

<details>
<summary><strong>Q4. You have 10 minutes left and no efficient solution. What do you do?</strong></summary>

I write the brute force, because it is the version I am most likely to get right quickly. I test it on the sample and the smallest input. I submit it at once if the site lets me submit again, and otherwise before the time ends. If time remains, I make a special case faster without deleting the working code.

</details>

<details>
<summary><strong>Q5. In your catalog, why does a backup store the time left and not the expiry time?</strong></summary>

A restore happens later than the backup, and each product must get back the life it had left. An old expiry time would give a shorter life, or none at all. With the time left, I add the restore time. A product that lives forever needs a special case, so that this addition does not overflow.

</details>
