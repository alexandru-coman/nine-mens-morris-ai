# 🧠 Nine Men's Morris AI

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![AI Approaches](https://img.shields.io/badge/AI%20Methods-A*%20%7C%20Minimax%20%7C%20Bayesian-brightgreen)](#)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-orange.svg)](#)

A comprehensive, state-of-the-art Artificial Intelligence implementation for the classic board game **Nine Men's Morris**. This research-oriented repository explores and benchmarks three distinct computational paradigms: Heuristic Search, Adversarial Search, and Probabilistic Decision Making.

---

## ✨ Features

- **Multi-algorithmic approach**: Compares Heuristic Search, Adversarial Search, and Probabilistic Models.
- **Optimized Minimax**: Includes Alpha-Beta Pruning to drastically reduce the search space.
- **Robust Evaluation Metrics**: Sophisticated board state evaluation weighting material advantage, mobility, and strategic positioning.
- **Bayesian Decision Theory**: Implements a probabilistic model to infer optimal moves based on board configurations.
- **Clean Architecture**: Modular and well-documented codebase tailored for AI researchers and enthusiasts.

---

## 🛠 Tech Stack

- **Language:** Python 3.8+
- **Core Algorithms:** A*, IDA*, Minimax with Alpha-Beta Pruning, Bayesian Networks
- **Libraries/Dependencies:** Standard Python Libraries (no heavy external dependencies required for core logic)

---

## 🔬 Algorithms & Mathematical Formulations

This project implements three distinct methodologies to solve and play Nine Men's Morris.

### 1. Heuristic Search (A* & IDA*)
Implemented in `main.py`, this approach frames the game as a shortest-path problem to a winning state.

- **A* Algorithm**: Uses a priority queue to explore nodes with the lowest estimated cost $f(n) = g(n) + h(n)$.
- **IDA* Algorithm**: Employs iterative deepening with a cost threshold using recursive backtracking.

**Heuristic Function ($h(n)$):**
We utilize the Euclidean distance to the nearest goal state, ensuring admissibility and consistency:
$$h(n) = \min_{goal \in goals} \sqrt{(x_n - x_{goal})^2 + (y_n - y_{goal})^2}$$

### 2. Adversarial Search (Minimax & Alpha-Beta Pruning)
Implemented in `improved-nine-mens-morris.py`, this method is ideal for zero-sum turn-based strategy games.

- **Minimax**: Explores the game tree up to a specified depth to find the optimal adversarial move.
- **Alpha-Beta Pruning**: Drastically optimizes the Minimax algorithm by pruning branches that cannot possibly influence the final decision.

**Evaluation Function:**
The board state is evaluated using a weighted linear combination of distinct tactical advantages:
$$E(s) = 3 \cdot \Delta_{pieces} + 6 \cdot \Delta_{mills} + 1 \cdot Mobility + 2 \cdot PotentialMills + 1 \cdot BlockedPieces$$

### 3. Probabilistic Inference (Bayesian Networks)
Implemented in `main2.py`, this approach introduces uncertainty and probability into the decision-making process.

The Bayesian model calculates the probability of winning given specific board features and selects the move maximizing this probability.

**Winning Probability ($P_{win}$):**
$$P_{win}(x) = 0.4 \cdot P(\text{Mills}) + 0.3 \cdot P(\text{Blocking}) + 0.2 \cdot P(\text{Pieces}) + 0.1 \cdot P(\text{Strategic Position})$$
This probabilistic formulation allows for highly robust and adaptive play against unpredictable opponents.

---

## 🚀 Setup & Installation

### Prerequisites
- Python 3.8 or higher
- Git

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/nine-mens-morris-ai.git
   cd nine-mens-morris-ai
   ```

2. **Run Heuristic Search (A* / IDA*):**
   ```bash
   python main.py
   ```

3. **Run Adversarial Search (Minimax):**
   ```bash
   python improved-nine-mens-morris.py
   ```

4. **Run Bayesian Model:**
   ```bash
   python main2.py
   ```

---

## 📊 Conclusion & Benchmarks

- **A\* / IDA\***: Highly optimal for general state-space searches, but computationally expensive as the branching factor increases.
- **Minimax with Alpha-Beta**: The most performant and reliable for this specific zero-sum game, evaluating deep tactical variations.
- **Bayesian Networks**: Offers a unique probabilistic perspective, creating highly flexible decision-making boundaries.

---
*Developed as a high-end exploration into artificial intelligence applied to classical board games.*