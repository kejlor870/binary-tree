# binary-tree

A simple C++ program implementing a binary search tree (BST) with interactive input from `stdin`, ASCII tree visualization in the console, and **in-order** traversal output.

## Features

- **Insertion (`insert`)** – builds the tree from space-separated integers (`<` goes left to `L`, `>=` goes right to `P`).
- **Input resilience** – invalid tokens (such as letters) in the input stream are skipped while valid integers are inserted.
- **Tree visualization (`printTree`)** – renders the tree structure in the terminal with `Root` and branch condition labels (`<` and `>=`).
- **In-order traversal (`printInOrder`)** – prints values in ascending order (including duplicates).
- **Memory cleanup (`~BinaryTree`)** – recursively deletes all allocated nodes when the object is destroyed.

## Repository Layout

```text
binary-tree/
├── C++/
│   └── main.cpp
└── README.md
```

## Example Usage

```text
=== DRZEWO BINARNE ===
Podaj liczby oddzielone spacjami: 10 5 15 3 7 15 abc 2

------- DRZEWO -------
└── Root: [ 10 ]
            ├── L (<10): [ 5 ]
            |            ├── L (<5): [ 3 ]
            |            |            └── L (<3): [ 2 ]
            |            └── P (>=5): [ 7 ]
            └── P (>=10): [ 15 ]
                        └── P (>=15): [ 15 ]

----------------------
Wypisanie in-order: 2 3 5 7 10 15 15
```

## Code Overview

- `Node` – stores a single `value` and `left` / `right` child pointers.
- `BinaryTree` – manages the root pointer, `insert`, `printTree`, `printInOrder`, and destructor cleanup.
- `main` – reads a line of input, parses integers with `std::stringstream`, and prints both views.
