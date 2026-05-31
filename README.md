> **Source code not published, available upon request** — developed as part of a university course project and kept off GitHub out of respect for the assignment.

# Chess Game Reviewer

A C++ command-line chess game reviewer built on a hand-written doubly linked list with manual memory management  (no `std::list` or smart pointers). It loads a whitespace-delimited move file and lets you step forward and backward through the game from the keyboard, displaying each player-move with its turn number, side to move, algebraic notation, and a color-correct Unicode chess piece.

I wrote this for a programming course, entirely without AI assistance. The point of the assignment was to implement the linked list and its memory management myself rather than letting the standard library handle allocation.

## Tech Stack

- **C++23** — uses the `<print>` library (`std::print` / `std::println`) for formatted output
- **g++-14** — compiled with `-std=c++23`
- **Standard library only** — `<fstream>` for file input, `<string>`, `<cctype>`; no external dependencies
- **Multi-file build** — `main.cpp` (entry point and file parsing), `DoubleLinked.hpp` (class declaration, `Node` struct, getters and mutators), and `DoubleLinked.cpp` (list implementation). `main.cpp` includes the header file via `#include "DoubleLinked.hpp"`.

## Features

- **Loads a move file** — reads a whitespace-delimited file of moves in standard algebraic notation (one pair of white/black moves per line), and builds one list node per half-move
- **Keyboard navigation** — `n` steps to the next move, `p` steps to the previous move, `q` ends the review
- **Per-move display** — shows the turn number, color (White/Black), the move itself, and the matching Unicode chess piece, e.g. `Turn 2: Black - Qh4# ♛`
- **Automatic turn and color tracking** — turn numbers and side-to-move are derived from move order at insertion time, not hard-coded in the file
- **Color-aware piece glyphs** — maps the move notation to the correct white or black Unicode piece (e.g. `N` → ♘/♞, pawn moves → ♙/♟)
- **Boundary handling** — reports "No previous move" / "No next move" at the ends of the game, and announces the winner based on who played the final (checkmating) move
- **Handles uneven games** — a game that ends on a white checkmate with no black reply parses correctly

## Demo

### Fool's Mate (`foolsmate.dat`)

**Input file:**

```text
f3 e5
g4 Qh4#
```

**Session output:**

```text
Enter a game to review: foolsmate.dat

---Game Start---
Turn 1: White - f3 ♙

Enter n/p/q: p
No previous move....

Enter n/p/q: n
Turn 1: Black - e5 ♟

Enter n/p/q: p
Turn 1: White - f3 ♙

Enter n/p/q: n
Turn 1: Black - e5 ♟

Enter n/p/q: n
Turn 2: White - g4 ♙

Enter n/p/q: n
Turn 2: Black - Qh4# ♛

Enter n/p/q: n
No next move...
Game ended with Black Winning

Enter n/p/q: p
Turn 2: White - g4 ♙

Enter n/p/q: q
--- Ending Review ---
```

### Miniature game (`miniature_game.txt`)

**Input file:**

```text
e4 c6
d4 d5
Nc3 dxe4
Nxe4 Nf6
Qd3 e5
dxe5 Qa5+
Bd2 Qxe5
h5 Nxe4
Qd8+ Kxd8
Bg5+ Ke8
Rd8#
```

**Session output:**

```text
Enter a game to review: minature_game.txt

---Game Start---
Turn 1: White - e4 ♙

Enter n/p/q: n
Turn 1: Black - c6 ♟

Enter n/p/q: n
Turn 2: White - d4 ♙

Enter n/p/q: p
Turn 1: Black - c6 ♟

Enter n/p/q: p
Turn 1: White - e4 ♙

Enter n/p/q: p
No previous move....

Enter n/p/q: n
Turn 1: Black - c6 ♟

Enter n/p/q: n
Turn 2: White - d4 ♙

Enter n/p/q: n
Turn 2: Black - d5 ♟

Enter n/p/q: n
Turn 3: White - Nc3 ♘

Enter n/p/q: n
Turn 3: Black - dxe4 ♟

Enter n/p/q: n
Turn 4: White - Nxe4 ♘

Enter n/p/q: n
Turn 4: Black - Nf6 ♞

Enter n/p/q: n
Turn 5: White - Qd3 ♕

Enter n/p/q: n
Turn 5: Black - e5 ♟

Enter n/p/q: n
Turn 6: White - dxe5 ♙

Enter n/p/q: n
Turn 6: Black - Qa5+ ♛

Enter n/p/q: n
Turn 7: White - Bd2 ♗

Enter n/p/q: n
Turn 7: Black - Qxe5 ♛

Enter n/p/q: n
Turn 8: White - h5 ♙

Enter n/p/q: n
Turn 8: Black - Nxe4 ♞

Enter n/p/q: n
Turn 9: White - Qd8+ ♕

Enter n/p/q: n
Turn 9: Black - Kxd8 ♚

Enter n/p/q: n
Turn 10: White - Bg5+ ♗

Enter n/p/q: n
Turn 10: Black - Ke8 ♚

Enter n/p/q: n
Turn 11: White - Rd8# ♖

Enter n/p/q: n
No next move...
Game ended with White Winning

Enter n/p/q: p
Turn 10: Black - Ke8 ♚

Enter n/p/q: q
--- Ending Review ---
```

## How to Run

Minimal compile-and-run for the multi-file layout (source not included in this repo):

### Prerequisites

- A `C++23` compiler with `<print>` support (I used `g++-14`)
- A terminal set to UTF-8 so the Unicode chess pieces render correctly

### Usage

```bash
g++-14 -std=c++23 main.cpp DoubleLinked.cpp -o gamereview

./gamereview
```

The program prompts for a game file, then waits for `n` / `p` / `q` input.

**Input file format:** each line holds a white move and a black move separated by a space, in standard algebraic notation. The final line may contain a single white move if white delivers checkmate.

## Design Decisions

- **Manual doubly linked list with `new`/`delete` instead of `std::list` or smart pointers.** The class owns the entire allocation lifecycle: `push_back` allocates each node, and the destructor walks the list (via `pop_back`) freeing every node on exit so nothing leaks. This was the core requirement, and it forced me to reason about ownership and the order of pointer updates directly rather than letting the standard library hide it.  

- **A `m_current` cursor pointer for navigation.** The list keeps `head` and `tail` for structure, but a separate `current` pointer tracks where the user is in the game. Stepping forward or backward is just reassigning `current` to `current->next` or `current->prev` — an O(1) move with no re-traversal, since the prev links already exist.  

- **Turn number and color are computed once, at insertion.** Rather than recalculating whose move it is during traversal, `push_back` reads the previous node's color: if it was white, this node becomes black on the same turn; if it was black, the turn counter increments and this node becomes white. Storing it on the node keeps the display code a plain read.  

- **Piece glyph chosen from the first character of the move.** An uppercase first letter (`N`, `Q`, `K`, `B`, `R`) names a piece; anything else is a pawn. The node's color flag then selects the white or black Unicode codepoint. Keeping this in one `setPiece` function means the print loop doesn't have to know anything about notation.

