<h1 align="center">🧪 Exam Rank 05</h1>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B98-00599C?style=for-the-badge&logo=cplusplus&logoColor=white">
  <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white">
  <img src="https://img.shields.io/badge/42_exam-passed-success?style=for-the-badge">
</p>

<p align="center">
My practice and solutions for the <b>42 Exam Rank 05</b>: operator overloading in C++ (<code>vect2</code>, <code>bigint</code>), polymorphism with multiple inheritance (<code>polyset</code>), and two algorithmic C subjects (<code>bsq</code>, Game of Life).
</p>

---

## 📑 Table of contents

- [Overview](#-overview)
- [vect2](#-vect2)
- [bigint](#-bigint)
- [polyset](#-polyset)
- [bsq](#-bsq)
- [Game of Life](#-game-of-life)
- [Repository structure](#-repository-structure)
- [Build & test](#-build--test)
- [What I learned](#-what-i-learned)

---

## 🔎 Overview

| Folder | Language | Topic | Key idea |
|:--|:--|:--|:--|
| `vect2/` | C++ | 2D vector class | Operator overloading, friend functions |
| `bigint/` | C++ | Arbitrary-precision integer | Big-number arithmetic stored as digits |
| `polyset/` | C++ | Bags and sets | Abstract classes, virtual inheritance, wrapper class |
| `bsq/` | C | Biggest square in a map | Dynamic programming |
| `game_of_life.c/` | C | Conway's Game of Life | Grid simulation from stdin commands |

Each folder has the subject (`subject.txt`) and my solution, plus the test `main` when one is given.

---

## ➕ vect2

A 2D vector of `int`s that behaves like a math vector.

| Operation | Supported |
|:--|:--|
| Access | `v[0]`, `v[1]` (const and non-const) |
| Arithmetic | `+`, `-`, unary `-`, `+=`, `-=` |
| Scalar | `v * 2`, `2 * v` (friend), `*=` |
| Increment | `++v`, `v++`, `--v`, `v--` |
| Compare | `==`, `!=` |
| Print | `std::cout << v` → `{x, y}` |

```cpp
vect2 v(2, 2);
std::cout << v * 2 << std::endl;     // {4, 4}
std::cout << (v + vect2(1, 3)) << std::endl;  // {3, 5}
```

---

## 🔢 bigint

An **unsigned integer of any size**, stored digit by digit, so it never overflows.

| Operation | Supported |
|:--|:--|
| Addition | `+`, `+=`, `++` (pre / post) — column addition with carry |
| Comparison | `==`, `!=`, `<`, `<=`, `>`, `>=` |
| Digit shift | `<<`, `>>`, `<<=`, `>>=` — shifts **decimal digits**: `42 << 3 = 42000`, `1337 >> 2 = 13` |
| Print | `std::cout << n`, without leading zeros |

```cpp
bigint a(42);
bigint b(std::string("99999999999999999999"));
std::cout << a + b << std::endl;      // 100000000000000000041
std::cout << (a << 3) << std::endl;   // 42000
```

---

## 👜 polyset

Given classes: an abstract `bag`, an abstract `searchable_bag`, and two implementations `array_bag` (array) and `tree_bag` (binary search tree).

**Part 1** — `searchable_array_bag` and `searchable_tree_bag` add `has(value)` to the two bags:

```
                bag (abstract)
              /      |       \
   (virtual) /       |        \ (virtual)
     array_bag  searchable_bag  tree_bag
          \        /     \        /
   searchable_array_bag  searchable_tree_bag
```

`virtual` inheritance avoids having two copies of `bag` (the diamond problem).

**Part 2** — `set` wraps any `searchable_bag` and only inserts a value if it isn't already there, turning a bag into a **set** without duplicates.

---

## 🟩 bsq

Find the **biggest square** of empty cells in a map and fill it.

- The first line gives the number of lines and the three characters: empty, obstacle, full (`9.ox`).
- Dynamic programming: for each cell, the biggest square ending there is `1 + min(left, up, up-left)` (`min3`).
- Keep the best `{x, y, size}`; on ties, the top-most then left-most square wins.
- Print the map with the square drawn using the "full" character. Invalid maps print `map Error`.

---

## 🧬 Game of Life

```bash
./life width height iterations
```

1. A **pen** starts at the top-left corner of the board.
2. Commands on stdin draw the starting pattern: `w a s d` move the pen, `x` toggles drawing.
3. Then `iterations` generations of Conway's rules are simulated:
   - a live cell with 2 or 3 live neighbours survives,
   - a dead cell with exactly 3 live neighbours is born,
   - everything else dies; cells outside the board are dead.
4. The board is printed with `O` for live cells and a space for dead ones.

```console
$ echo 'sdxddssaaww' | ./life 5 5 0

 OOO
 O O
 OOO

```

---

## 📂 Repository structure

```
exam_rank5/
├── vect2/            vect2.hpp  vect2.cpp  main.cpp  subject.txt
├── bigint/           bigint.hpp bigint.cpp main.cpp  subject.txt
├── polyset/          bag.hpp  array_bag.*  tree_bag.*  searchable_bag.hpp
│                     searchable_array_bag.*  searchable_tree_bag.*  set.*  main.cpp  subject.txt
├── bsq/              bsq.c  test.c  map
└── game_of_life.c/   gol.c  mygol.c  test.c  subject.txt
```

---

## 🚀 Build & test

```bash
git clone git@github.com:YoussefTalai/exam_rank5.git
cd exam_rank5

# C++ subjects
cd vect2 && c++ -Wall -Wextra -Werror -std=c++98 *.cpp -o vect2 && ./vect2

# C subjects
cd bsq && cc -Wall -Wextra -Werror bsq.c -o bsq && ./bsq map
```

---

## 💡 What I learned

- Designing classes whose operators feel natural to use
- Representing numbers bigger than any built-in type
- Multiple and virtual inheritance (the diamond problem)
- Dynamic programming on a grid
- Solving and debugging quickly under exam conditions

---

## 👤 Author

**Youssef Talai** — [`ytalai`](https://profile.intra.42.fr/users/ytalai) · 1337 Khouribga
