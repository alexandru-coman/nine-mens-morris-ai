# 🧠 Nine Men's Morris AI

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Methods](https://img.shields.io/badge/Methods-Minimax%20%7C%20Weighted%20scoring%20%7C%20A*-brightgreen)](#)

Search and game AI for the board game **Nine Men's Morris**, written in Python. There are three separate scripts: a Minimax player, a player based on a weighted score, and A*/IDA* pathfinding on a graph.

---

## 🔬 How it works

### 1. Minimax with alpha-beta pruning

`improved-nine-mens-morris.py` searches the game tree to a fixed depth and returns the best move. Alpha-beta pruning is optional, so the two versions can be compared.

Each position is scored from the point of view of `x`, as a weighted sum of differences between the two players:

$$E(s) = 3 \cdot \Delta_{pieces} + 6 \cdot \Delta_{mills} + 1 \cdot \Delta_{mobility} + 2 \cdot \Delta_{potential\ mills} + 1 \cdot \Delta_{blocked}$$

Won and lost positions score 1000 and -1000.

### 2. Weighted scoring

`main2.py` rates every free position where `x` could place a piece and picks the best one. The score is between 0 and 1:

$$score = 0.4 \cdot mills + 0.3 \cdot blocking + 0.2 \cdot pieces + 0.1 \cdot key\ positions$$

Each term is the share that belongs to `x`. The weights are set by hand and not learned from games, so the result is a heuristic and not a real probability, even though the functions are named `bayesian_*`.

### 3. A* and IDA*

`main.py` finds a path from a start node to the nearest goal on a weighted graph with 24 nodes. It is a pathfinding exercise and does not play the game.

- **A\*** expands the node with the lowest $f(n) = g(n) + h(n)$, using a priority queue.
- **IDA\*** does a depth-first search with a limit on $f(n)$ that grows at each iteration.

The heuristic is the straight-line distance to the nearest goal:

$$h(n) = \min_{goal \in goals} \sqrt{(x_n - x_{goal})^2 + (y_n - y_{goal})^2}$$

---

## 🚀 Setup & Installation

### Prerequisites
- Python 3.8 or higher
- NumPy (imported by `main2.py`)
- Git

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/alexandru-coman/nine-mens-morris-ai.git
   cd nine-mens-morris-ai
   ```

2. **Run A* / IDA*:**
   ```bash
   python main.py
   ```

3. **Run Minimax:**
   ```bash
   python improved-nine-mens-morris.py
   ```

4. **Run the weighted scoring player:**
   ```bash
   python main2.py
   ```

---

## 📄 License

[MIT](./LICENSE)