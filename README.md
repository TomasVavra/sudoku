# Sudoku solver

A command-line Sudoku solver in modern C++ (C++20).

## How it works

1. **Constraint propagation.** Every cell keeps a set of candidate numbers. The solver repeatedly
   - removes candidates that already appear in the same row, column or 3×3 block,
   - fills a cell when only one candidate is left,
   - fills a cell when a number can go to only one place in its row, column or block,

   until the grid stops changing. Many puzzles are solved by this logic alone.
2. **Backtracking.** If logic is not enough, the solver picks the empty cell with the fewest
   candidates, tries each of them on a copy of the grid and runs the propagation again,
   going back when it reaches a contradiction.

At the end the result is checked: every cell filled, no duplicates in any row, column or block.

## Code structure

| File | Contents |
|---|---|
| `Grid.hpp` | Data model: `Cell` (value + candidates), `Grid` (9×9 cells), row/column/block views |
| `functions.hpp/.cpp` | Propagation rules, validation, backtracking, printing |
| `main.cpp` | Puzzle input and the solve sequence |

## Build and run

```bash
g++ -std=c++20 -Wall -O2 main.cpp functions.cpp -o sudoku
./sudoku
```

The puzzle is set in `main.cpp` (`instructions`, `0` = empty cell); `Instructions.txt` holds more examples.
