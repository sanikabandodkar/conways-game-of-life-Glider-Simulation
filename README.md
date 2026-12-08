# Conway's Game of Life: Glider Simulation

## Overview
A Python implementation of Conway's Game of Life, a cellular automaton that simulates the evolution of cells based on simple mathematical rules.

This project visualizes how an initial pattern of living cells evolves across generations, using a Glider pattern.

## Concepts Used
- NumPy arrays
- 2D grid manipulation
- Nested loops and conditional logic
- Neighbour detection
- Cellular automaton rules
- Matplotlib animation

## How It Works
Each cell in the grid can either be alive (1) or dead (0).

The next generation is determined by four rules:
1. A living cell with fewer than two living neighbours dies.
2. A living cell with two or three living neighbours survives.
3. A living cell with more than three living neighbours dies.
4. A dead cell with exactly three living neighbours becomes alive.

The simulation updates the grid generation by generation and visualizes the movement of the Glider pattern.

## Technologies
- Python
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run

Install the required libraries:

```bash
pip install numpy matplotlib
```

Open `glider.ipynb` in Jupyter Notebook and run the cells.
