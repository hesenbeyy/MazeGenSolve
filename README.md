# 🧩 Maze Generator & Pathfinding Visualizer (C++ / SFML)

[![CI](https://github.com/hesenbeyy/MazeGenSolve/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/hesenbeyy/MazeGenSolve/actions/workflows/ci.yml)

A visual maze generation and pathfinding project built using C++ and SFML.

This project demonstrates algorithmic maze generation and shortest-path finding with real-time, step-by-step visualization. It allows users to watch the computer carve out a perfect maze, interactively select their start and finish points, and watch Dijkstra's algorithm hunt for the most efficient route.

## 🎥 Demos

**Part 1: Maze Generation** 📌 A video showcasing the Recursive Backtracking generation process step-by-step.

https://github.com/user-attachments/assets/61156c85-00ab-4ce3-bcb0-a7358b895ac1

**Part 2: Dijkstra's Pathfinding** 📌 A video showcasing the shortest path search and path reconstruction.

https://github.com/user-attachments/assets/96ea997c-0b7e-4e48-80bd-ef9a58bd4e76

---

## 🎮 Interactive Controls

Once the maze is fully generated, you can interact with the grid:

* **Left Click (1st time):** Sets the **Start** point (Red).
* **Left Click (2nd time):** Sets the **Finish** point (Green).
* **Press `S`:** Starts the Dijkstra Pathfinding visualization.
* **Press `R`:** Generate a new maze and clear both endpoints and the previous path. Wait for the animation to finish before selecting again.
* **Press `ESC`:** Closes the window.

---

## 📌 Project Overview

### 🟢 Part 1 — Maze Generation (Completed ✅)

The maze is generated using the **Recursive Backtracking** algorithm (Depth-First Search with a stack). It creates a "perfect maze" (a maze with no loops and exactly one path between any two cells).

### 🔵 Part 2 — Dijkstra’s Algorithm (Completed ✅)

Finds the absolute shortest path between the user-selected start and finish cells using a **Priority Queue**. It accounts for generated walls and reconstructs the path once the finish is reached.

---

## 🏗 Project Structure

```text
src/
├── main.cpp        # Entry point, event handling, and main loop
├── maze.hpp        # Maze class: grid logic, generation, pathfinding, drawing
├── stack.hpp       # Custom Stack implementation for DFS backtracking
├── structs.hpp     # Cell structure (walls, visited states, row/col mapping)
├── macros.hpp      # Constants (CELL_SIZE, ROWS, COLS, directions)
└── CMakeLists.txt

```

---

## 🛠 Technologies & Concepts Used

* **C++20** & **SFML** (Simple and Fast Multimedia Library)
* **Graph Traversal:** Depth-First Search (DFS) & Dijkstra's Algorithm
* **Data Structures:** Stacks, Vectors, and Priority Queues
* **Grid Mathematics:** 2D (row/col) to 1D array index mapping

---

## 🚀 How to Build & Run

Use CMake 3.15+, a C++20 compiler and **SFML 2.6.x** with its development headers. SFML 3 uses a different API. Run the commands below from the repository root. The CMake project lives in `src/`.

```sh
git clone https://github.com/hesenbeyy/MazeGenSolve.git
cd MazeGenSolve
```

### Windows (PowerShell, Visual Studio)

Install the Desktop development with C++ workload and a matching x64 MSVC build of SFML 2.6.x. Replace the example path with your extracted SFML directory. Use a CMake version that supports your installed Visual Studio generator.

```powershell
$sfml = "C:\SDKs\SFML-2.6.2"
cmake -S src -B build -A x64 "-DSFML_DIR=$sfml\lib\cmake\SFML"
cmake --build build --config Release
$env:Path = "$sfml\bin;$env:Path"
.\build\Release\MazeGenerator.exe
```

### Linux and macOS

On Ubuntu or Debian, check `apt-cache policy libsfml-dev`. If the candidate is 2.6.x, install it with `sudo apt install build-essential cmake libsfml-dev`. On macOS, install the Xcode command line tools and CMake. If your package manager does not supply 2.6.x, install SFML 2.6.x separately and append `-DSFML_DIR=/path/to/lib/cmake/SFML` to the configure command, pointing to the directory containing `SFMLConfig.cmake`.

```sh
cmake -S src -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/MazeGenerator
```

### Check reset

Select two cells, press `S` and wait for the path. Press `R`, then press `S` before selecting new cells. No search should start. Select two different cells and check that the red and green markers appear and that `S` solves the new maze. Repeat after selecting only the start cell.

---

## 💡 Author Notes

This project was built to strengthen my understanding of:

* Graph traversal algorithms and real-time visualization.
* Memory management and clean class architecture in C++.
* Handling real-time rendering loops and window events.

---
