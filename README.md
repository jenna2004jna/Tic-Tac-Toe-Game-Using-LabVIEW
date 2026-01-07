# Tic Tac Toe — LabVIEW

A classic Tic Tac Toe game implemented in NI LabVIEW with a simple, user-friendly front panel UI for two players.

---

## 🔹 Project Overview

This project is a 3×3 Tic Tac Toe game built in LabVIEW. Two players (X and O) take turns clicking board cells on the front panel. The application detects wins and draws automatically and provides a Reset button to start a new round.

---

## 🎯 Features

- Clean 3×3 game board UI
- Two-player mode (Player X vs Player O)
- Automatic win / draw detection
- Reset button to start a new game
- Status indicator showing current player and game result

---

## 🧩 Implementation Details

- Each board cell is implemented with Boolean / Enum controls on the front panel.
- Game logic implemented in the block diagram using:
  - Case Structures
  - Shift Registers
  - Arrays and indexing
  - A simple state-machine/event-driven approach
- Win/draw checks performed after each move (rows, columns, diagonals).

---

## 🚀 How to Run

1. Open `TicTacToe.vi` in LabVIEW (LabVIEW 2020 or later recommended).
2. Click the Run arrow in LabVIEW.
3. Players take turns clicking the board cells.
4. Game status (current player or result) appears in the status indicator.
5. Press the `Reset` button to clear the board and start a new game.

---

## 📂 Files Included

- `TicTacToe.vi` — Main VI with front panel and block diagram logic  
- `SubVIs/` — (if present) helper VIs for win checks and initialization  
- `Icons & Controls/` — custom controls and icons used for the UI  
- `images/image_1.png` — front panel screenshot (included)

---

## 🧪 Game Logic Flow

1. Initialize an empty board array.
2. Track the current player using a shift register.
3. Update the board when a cell is clicked.
4. Check rows, columns, and diagonals for a winner.
5. Display result (win/draw) and lock the board until reset.

---

## 📸 Screenshot

Front panel screenshot (included in this repository):

![Front Panel Screenshot](image_1.png)

(If the image doesn't display, ensure `images/image_1.png` exists in the repository and the path is correct.)

---

## 🛠 Requirements

- LabVIEW 2020 or later
- Windows PC with NI Runtime (optional, required only if using an executable build)

---

## 🤝 Future Improvements

- Single-player mode with AI (minimax or heuristics)
- Persistent score tracking across rounds
- Build an executable for easy distribution
- Add sound effects and animations

---

## 📚 Learning Outcomes

- LabVIEW front panel (UI) design
- Array manipulation and indexing in block diagrams
- Event handling and state management
- Building conditional logic with Case Structures and Shift Registers

---

## 📢 Conclusion

A simple and effective demonstration of building an interactive LabVIEW application with a clear UI and concise decision logic. Great as a learning project for LabVIEW fundamentals and small-scale application design.

---

Made by: Jenna — BE ECE | Embedded Enthusiast (jenna2004jna)
