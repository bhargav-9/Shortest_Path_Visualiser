# 🗺️ Pathfinding Visualizer

An interactive, browser-based pathfinding visualizer that animates popular graph traversal and shortest-path algorithms on a dynamic grid. Draw walls, generate mazes, drag start/end nodes, and watch the algorithm explore in real time.

---

## 🚀 Live Demo

> Open `index.html` directly in your browser — no installation required.

---

## ✨ Features

- 🔍 **5 Algorithms** — BFS, DFS, Dijkstra's, Greedy Best-First, and A\*
- 🧩 **Maze Generation** — Recursive Division algorithm with animated wall drawing
- 🖱️ **Interactive Grid** — Click or drag to place/remove walls; drag the source and target nodes anywhere
- 🎨 **Animated Visualization** — Smooth cell-by-cell animation for both the explored frontier and the final shortest path
- ⚡ **Speed Control** — Slow / Normal / Fast animation speeds
- 🔲 **Pixel Size Control** — Adjust grid cell size (14px – 26px) to trade detail for performance
- 🧹 **Clear Options** — Clear only the path, or reset the entire board
- 📱 **Responsive Layout** — Grid auto-sizes to the available browser window

---

## 🧠 Algorithms

| Algorithm | Guarantees Shortest Path | Weighted | Strategy |
|---|---|---|---|
| **BFS** | ✅ Yes | ❌ No | Explores layer by layer (queue) |
| **DFS** | ❌ No | ❌ No | Explores as deep as possible (recursive) |
| **Dijkstra's** | ✅ Yes | ✅ Yes | Expands lowest-cost node (min-heap) |
| **Greedy Best-First** | ❌ No | ❌ No | Chases heuristic (Manhattan distance) |
| **A\*** | ✅ Yes | ✅ Yes | g(n) + h(n) — optimal & informed |

> All algorithms use a **Manhattan distance** heuristic where applicable.  
> Edge weights between adjacent cells are uniform (cost = 1).

---

## 🗂️ Project Structure

```
Shortest_Path_Visualiser/
└── Shortest_Path_Visualiser-main/
    └── Path-Visualizer-main/
        ├── index.html        # App shell & navigation UI
        ├── app.js            # All algorithm logic, grid rendering & interactions
        ├── css/
        │   ├── main.css      # Layout, navbar, grid styles
        │   └── utility.css   # Cell state styles (visited, wall, path, source, target)
        └── assets/           # Static assets / images
```

---

## 🖥️ How to Run

### Option 1 — Open directly (simplest)
Navigate to `Shortest_Path_Visualiser-main/Path-Visualizer-main/` and double-click `index.html`. It opens straight in your browser.

### Option 2 — Python local server (recommended)
```bash
cd Shortest_Path_Visualiser-main/Path-Visualizer-main
python -m http.server 8080
```
Then visit → **http://localhost:8080**

### Option 3 — Node.js
```bash
npx serve Shortest_Path_Visualiser-main/Path-Visualizer-main
```
Then visit the URL printed in the terminal (usually **http://localhost:3000**).

---

## 🎮 How to Use

1. **Pick an algorithm** from the *Algorithms* dropdown in the navbar.
2. **Draw walls** by clicking or dragging across the grid cells.
3. **Move the start/end nodes** by dragging the green (source) or red (target) cells.
4. **Generate a maze** automatically using the *Generate Maze* button.
5. Hit **Visualize** to run the selected algorithm and watch the animation.
6. Use **Clear Path** to remove the visualization while keeping your walls.
7. Use **Clear Board** to reset everything and start fresh.

---

## 🛠️ Tech Stack

| Technology | Role |
|---|---|
| **HTML5** | Grid structure & UI layout |
| **Vanilla CSS** | Styling, animations, cell states |
| **Vanilla JavaScript (ES6 Modules)** | Algorithm logic, DOM manipulation, events |

> No frameworks, no dependencies, no build step required.

---

## 📸 Color Legend

| Color | Meaning |
|---|---|
| 🟢 Green | Source node |
| 🔴 Red | Target node |
| ⬜ White | Unvisited cell |
| 🔵 Blue | Visited / explored cell |
| ⬛ Dark | Wall |
| 🟡 Yellow | Final shortest path |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
