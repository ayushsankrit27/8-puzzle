# 8 PUZZLE GAME

A browser-based **8-Puzzle** game with an AI solver, smooth animations, and a neon cyberpunk UI — built with pure HTML, CSS, and vanilla JavaScript. No frameworks, no dependencies, no build step.

---

## Live Demo

> Open `index.html` directly in any modern browser — no server required.

---

## What is the 8-Puzzle?

The **8-Puzzle** is a classic sliding tile game played on a **3×3 grid** containing tiles numbered **1–8** and one **blank space**.

```
┌───┬───┬───┐
│ 1 │ 2 │ 3 │   ← Goal State
├───┼───┼───┤
│ 4 │ 5 │ 6 │
├───┼───┼───┤
│ 7 │ 8 │   │
└───┴───┴───┘
```

The objective is to slide tiles into the blank space, one at a time, until the board matches the **goal state** shown above — in as few moves as possible.

---

## How to Play

### Manual Play
1. Open `index.html` in your browser.
2. A **randomly shuffled** board is generated on load.
3. The **Initial** and **Goal** states are shown at the top for reference.
4. **Click any tile** adjacent to the blank space to slide it in.
5. Keep sliding tiles until the board matches the goal state.
6. Your **move count** is tracked live at the bottom.
7. When solved, your moves are compared against the **AI's optimal solution**.

### Controls

| Button | Action |
|--------|--------|
| **Restart** | Generates a new random board and resets the move counter |
| **Hint** | Automatically makes the single best move toward the solution using the Manhattan Distance heuristic |
| **Auto Solve** | Runs the full AI solver and animates every step of the optimal solution |

---

## How the AI Solver Works

### Algorithm — Breadth-First Search (BFS)
The solver uses **BFS** starting from the `initialState` recorded when the board was first loaded.

- Explores all possible board states level by level.
- Guarantees the **shortest (optimal) path** to the goal.
- Uses a `Set` of visited states to avoid revisiting.
- Returns the full path (sequence of board states) from initial → goal.

```
solve(initialState)
  → BFS over state space
  → Returns: [ state0, state1, ..., goalState ]
```

### Hint Heuristic — Manhattan Distance
The **Hint** button uses the **Manhattan Distance** heuristic to rank all possible next moves and picks the best one:

$$h(s) = \sum_{i=1}^{8} \left( |x_i - x_i^*| + |y_i - y_i^*| \right)$$

Where $(x_i, y_i)$ is the current position of tile $i$ and $(x_i^*, y_i^*)$ is its goal position.

### Smooth Animation
Tiles are moved using **CSS transitions** (`transition: all 0.25s ease-in-out`) with absolute positioning. The `animateMove()` function repositions tiles by updating `left` and `top` inline styles, letting CSS handle the smooth slide effect without any animation library.

---

## Features

- **Random shuffle** — board is shuffled with 30 random valid moves (guarantees solvability)
- **Smooth tile animations** — CSS transition-based sliding
- **AI Auto Solve** — BFS optimal solution with step-by-step animation
- **Hint system** — Manhattan distance heuristic guides the next best move
- **Move counter** — tracks total moves taken
- **Move comparison** — shows your moves vs. AI's optimal count on completion
- **Initial / Goal preview** — mini grids displayed at top for reference
- **Neon cyberpunk UI** — Orbitron font, neon green glow, scanline overlay, no external dependencies

---

## Project Structure

```
📁 aiproject/
└── index.html       # Complete game — HTML + CSS + JS in one file
└── README.md        # This file
```

All game logic, styles, and markup are self-contained in a single `index.html` file.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5 |
| Styling | CSS3 (Variables, Flexbox, Grid, Transitions) |
| Logic | Vanilla JavaScript (ES6+) |
| Fonts | Google Fonts — Orbitron, Rajdhani |
| AI | BFS + Manhattan Distance heuristic |

---

## Getting Started

### Run Locally
```bash
# Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git

# Navigate into the folder
cd <your-repo>

# Open in browser (Windows)
start index.html

# Open in browser (macOS)
open index.html

# Open in browser (Linux)
xdg-open index.html
```

No `npm install`, no build step, no server needed.

### Deploy to GitHub Pages
1. Push the repository to GitHub.
2. Go to **Settings → Pages**.
3. Set source to `main` branch, `/ (root)`.
4. Your game will be live at `https://<your-username>.github.io/<your-repo>/`.

---

## Algorithm Complexity

| Metric | Value |
|--------|-------|
| State space | 9! / 2 = **181,440** reachable states |
| BFS Time complexity | O(b^d) where b ≈ 3 (branching factor), d = solution depth |
| BFS Space complexity | O(b^d) — all visited states stored in memory |

> For deeply shuffled boards, BFS may explore thousands of states before finding the solution. The randomizer uses only 30 shuffle moves to keep solve times fast in the browser.

---

## License

MIT — free to use, modify, and distribute.
