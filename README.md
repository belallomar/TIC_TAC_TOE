# Tic-Tac-Toe (Python & Tkinter)

An early Python learning project exploring game state logic, desktop GUIs with `tkinter`, and heuristic decision-making for a Tic-Tac-Toe bot. Built and iterated inside a Jupyter Notebook (`.ipynb`) as three progressive implementations.

## What’s Inside the Notebook

1. **CLI Version vs. Computer Opponent (`print_board`, `check_win`, `get_computer_move`)**
   - Plays in the terminal using a 3x3 list board (`'X'` for human, `'O'` for computer).
   - Checks immediate winning moves for either player before falling back to a positional priority order (center, corners, then sides).

2. **Two-Player Desktop GUI (`tkinter`)**
   - Builds a 3x3 grid of `tkinter.Button` widgets centered on the screen with a turn indicator, win highlighting, tie detection, and a **Restart** button.

3. **GUI with Heuristic Bot (`bot_move`, `find_best_move`, `count_forks`)**
   - Separates board state (`board`) from UI buttons (`board_buttons`) and adds a priority-based bot for `'O'`:
     1. Take an immediate winning move
     2. Block an immediate opponent win
     3. Create a fork (two winning threats at once)
     4. Block the opponent's fork
     5. Take the center, opposite corner, open corner, or open side

## Tech Stack

- **Language:** Python 3
- **GUI Library:** `tkinter` (Python standard library)
- **Environment:** Jupyter Notebook

## Notes from an Earlier Build

This is an archived learning snapshot rather than a packaged app, so there are a few rough edges and quirks left as-is (such as multiple cells sharing global state in the notebook, an unused `import tkinter as tk` in the first cell, and a quirk in `count_forks()` where it checks winning moves across open cells).

## How to Run

Open the notebook in Jupyter Notebook, JupyterLab, or VS Code and run the cell corresponding to the version you want to try (note that each `tkinter` window blocks until closed).
