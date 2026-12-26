<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="CIS-221-82A---4.STACK icon"></p>

<div align="center">

# Templated Stack

**A generic C++ stack built on a circular linked list with a dummy node.**

</div>

Coursework: assignment 4 of CIS-221-82A, Data Structures.

## What it does

`Stack<T>` offers `push`, `pop`, `top`, `size`, `is_empty`, copy, assignment and comparison. `pop` and `top` throw `Underflow` on an empty stack.

## How to build and test

```sh
g++ Stack_T-Test.cpp -o stack_test && ./stack_test
```

`Stack_T.h` includes `Stack_T.cpp`, so do not compile that file separately.

## Credits

`Stack_T.cpp` is my implementation. The headers of `Stack_T.h` and `Stack_T-Test.cpp` have blank author fields, as in a course template.
