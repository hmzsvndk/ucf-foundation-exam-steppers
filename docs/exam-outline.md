# Foundation Exam Structure (January 2022 – present)

Since January 2022 the UCF Computer Science Foundation Exam has four sections. The topic tags used throughout this repository (`A1` … `D3`) follow this outline. See [topics.md](topics.md) for every stepper grouped by topic.

## Section A — Basic Data Structures

**A1. Dynamic Memory Management in C** (tracing / coding)
- Allocating memory for a struct, an array, a 2D array, and an array of arrays
- Solving problems with arrays
- Freeing memory in all cases

**A2. Linked Lists** (tracing / coding)
- Allocating a new node (`malloc`), when to check for `NULL`, what `free` does
- Iteration vs. recursion
- Insertion, deletion, structural modification

**A3. Abstract Data Structures** (tracing / coding)
- Stacks: infix → postfix conversion, postfix evaluation, array and linked-list implementations
- Queues: array and linked-list implementations

## Section B — Advanced Data Structures

**B1. Binary Trees** (tracing / coding)
- Allocating nodes, `NULL` checks, what `free` does
- Traversals, recursion on trees, sum of nodes, height, other variants

**B2. Hash Tables and Binary Heaps** (tracing / coding)
- Hash tables: hash function properties, linear probing, quadratic probing, separate chaining
- Binary heaps: insertion, delete-min / delete-max

**B3. Advanced Tree Structures**
- AVL trees: tracing inserts, tracing deletes, searching
- Tries: tracing inserts, searching for a word

## Section C — Algorithm Analysis

**C1. Algorithm Analysis**
- Known data structures; best, average and worst cases; different implementations; analyzing new problems

**C2. Timing Questions**
- Set up with an unknown constant, solve for the constant, then apply the formula
- For loop questions, write out the summations

**C3. Summations and Recurrence Relations**
- Split into multiple summations, evaluate each with summation formulas, mind the indices
- Derive a recurrence from code; solve it by iteration

## Section D — Algorithms

**D1. Recursive Coding**
- Terminating condition + reduction to smaller instances of the same problem
- Towers of Hanoi, permutations, floodfill

**D2. Sorting**
- Insertion, selection, bubble, merge (merge step), quick (partition)

**D3. Base Conversion and Bitwise Operators**
- Base *b* ↔ base 10; converting between bases 2, 4, 8 and 16 through base 2
- Bitwise operators (`&`, `|`, `^`, `>>`, `<<`) and their set meanings; checking whether a bit is on or off

---

Source: the department's published exam outline. Past exams and official solutions are available on the [UCF Foundation Exam page](https://www.cs.ucf.edu/registration/exm/).
