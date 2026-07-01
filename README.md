# Sudoku Solver

A C++ console application that solves any valid 9x9 Sudoku puzzle using a recursive backtracking algorithm. You can input a puzzle manually through the console or load one from a text file.

## Features

- **Backtracking solver** — Recursively tries values 1-9 in each empty cell, validating against Sudoku rules (row, column, and 3x3 box constraints) and backtracking when a dead end is reached.
- **Two input methods**:
  - Manual entry, cell by cell, through the console.
  - Load a puzzle from a `.txt` file containing 81 space-separated values.
- **Formatted grid display** with box borders before and after solving.
- **Solve statistics** — reports how many times the recursive solving function was called.
- **Input validation** for both console and file input.

## Project Structure

```
.
├── Sudoku_Solver.cpp   # Main source code (SudokuGrid + SudokuSolver classes)
├── input1.txt          # Sample unsolved puzzle 1
├── input2.txt          # Sample unsolved puzzle 2
├── input3.txt          # Sample unsolved puzzle 3
├── input4.txt          # Sample invalid puzzle (used to test error handling)
├── answer1.txt         # Solved version of input1.txt
├── answer2.txt         # Solved version of input2.txt
├── answer3.txt         # Solved version of input3.txt
├── LICENSE             # MIT License
└── README.md
```

## Requirements

- A C++ compiler with Windows support (the program uses `<Windows.h>`), such as MSVC or MinGW on Windows.
- This program currently only compiles and runs on **Windows** because of the `<Windows.h>` dependency.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ANKITH4122/Sudoku-Solver.git
cd Sudoku-Solver
```

### 2. Compile

Using MinGW (g++):

```bash
g++ Sudoku_Solver.cpp -o SudokuSolver.exe
```

Using MSVC (Developer Command Prompt):

```bash
cl Sudoku_Solver.cpp
```

### 3. Run

```bash
SudokuSolver.exe
```

## Usage

When you run the program, you'll be presented with a menu:

```
======================
    Sudoku Solver
======================

Welcome to Sudoku Solver!
Before we start, you will have to input the puzzle into this program.

You can either:-
	1. Input the puzzle by entering the values manually. (Enter 1)
	2. Input the puzzle by reading a file with values in it. (Enter 2)
	   The file must not have a name > 20 characters.
	   The file must be in the same directory as this C++ file.
	   The file must have all 81 values seperated with spaces.
	   Blank cells must be filled in as 0 (eg; 1 0 0  2 0 0 ...).
	   --> 
```

### Option 1: Manual Entry

Enter a value (0-9) for each of the 81 cells when prompted. Use `0` for empty cells.

### Option 2: Load From File

Enter the name of a `.txt` file (e.g., `input1.txt`) located in the same directory as the executable. The file must contain 81 whitespace-separated integers from 0-9, where `0` represents an empty cell.

Example file format (see `input1.txt`):

```
0 6 8   0 0 0   9 3 0
0 4 2   0 0 0   6 0 0
1 9 0   0 8 0   0 4 0

0 8 5   2 0 1   0 0 7
7 0 0   8 9 0   0 0 0
2 0 9   0 0 7   5 0 3

0 2 0   0 0 0   0 5 0
8 5 0   0 4 0   7 6 0
4 7 3   0 5 0   0 0 9
```

Once the puzzle is loaded, the program will display the initial grid, solve it using backtracking, and display the solved grid along with the number of recursive calls made.

## Sample Puzzles

The repository includes three sample puzzles (`input1.txt`, `input2.txt`, `input3.txt`) along with their corresponding solutions (`answer1.txt`, `answer2.txt`, `answer3.txt`) so you can verify the solver's output. `input4.txt` contains an invalid puzzle (all `1`s except a single `0`) to demonstrate how the program handles unsolvable grids.

## How It Works

1. **`SudokuGrid`** stores the 9x9 puzzle and provides methods to get/set cell values, read input (from console or file), and display the grid.
2. **`SudokuSolver`** wraps a `SudokuGrid` and implements the solving logic:
   - `cellValueValid()` checks whether a candidate value conflicts with existing values in the same row, column, or 3x3 box.
   - `singleCellSolve()` is the recursive backtracking function: it finds the next empty cell, tries each valid candidate value, and recurses. If no candidate works, it backtracks by resetting the cell to `0` and returning to the previous call.
   - `gridSolved()` checks whether the grid is completely and correctly filled.
   - `solve()` runs the algorithm and prints whether a solution was found.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## Author

**ANKITH4122** — [GitHub](https://github.com/ANKITH4122)
