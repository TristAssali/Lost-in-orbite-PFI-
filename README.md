# 🛰️ Lost In Orbit – First-Person Sci-Fi Escape Game (Unity)

Lost In Orbit is a short (≈1 hour) atmospheric first-person escape experience built in Unity.  
The player awakens alone aboard a silent spacecraft drifting off-course. Power is failing, doors are sealed, and the only objective becomes clear: reach the escape pod before the ship loses all systems.

---

## 🎮 Core Gameplay Features

- First-person controller (movement, sprint, jump, camera look)
- Story-driven escape progression
- Access-controlled doors, terminals, and puzzle interactions
- Multi-scene structure leading to a final evacuation event
- Environmental exploration supported by narrative clues

---

## 🧠 Technical Highlights

### 🔹 Custom Physics: Vector Force Simulation

Designed and coded force behaviors inspired by:

- gravitational pull dynamics
- magnetic attraction & repulsion interactions

These forces were applied to objects to create controlled movement and puzzle mechanics based on directed vectors.

---

### 🔹 Maze Generation: DFS Pathfinding

Procedurally generated maze layouts using Depth-First Search (DFS):

- creates self-contained random labyrinth structures
- ensures unique navigation and replay variation
- guarantees solvable paths by stack-based DFS traversal

---

### 🔹 Interaction Framework

- Triggered door systems and control panels
- State-based locking/unlocking logic
- Visual feedback on terminal activation
- Puzzle gating and progression tracking

---

## 🕹️ Controls

| Action   | Key   |
|--------|------|
| Move   | WASD |
| Look   | Mouse |
| Jump   | Space |
| Sprint | Shift |
| Interact | E |

---

## 🚀 How to Play

### Run from Unity
- Clone or download the repository
- Open the project in Unity (matching version)
- Launch from the LaMap scene


## 👤 Author

**Tristan Assali**

GitHub: https://github.com/TristAssali

**Félix Nahmias**

Github: https://github.com/FelixNahmias

**Mathias Bergeron**

Github: https://github.com/mathgpt-ai

**Maria Victoria-Durand**

Github: https://github.com/MariaV496

---

## 🔖 Notes

This repository has been refreshed to only include the final game files, without the original commit history, so it’s suitable for public display.
