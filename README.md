# Delivery Route Optimization Capstone

## Project Overview
This project solves a logistics problem for E-commerce delivery using multiple algorithmic strategies. It optimizes a vehicle route starting from a warehouse to various customers, considering parcel value, weight constraints, and travel distance.

[cite_start]**Course:** Design and Analysis of Algorithms Lab [cite: 11]
[cite_start]**Assignment:** Capstone Assignment - Delivery Route Optimization [cite: 12]

## Algorithms Implemented

1.  **Greedy Strategy (0/1 Knapsack):** Used to select which parcels to load onto the truck based on the highest Value-to-Weight ratio without exceeding vehicle capacity (30 units)[cite: 36].
2.  **Traveling Salesman Problem (TSP - Brute Force):** Calculates the optimal route (minimized distance) to visit the selected customers and return to the warehouse[cite: 38].
3.  **Recurrence Relations (Held-Karp):** A recursive function implemented to estimate the minimum cost of visiting all nodes[cite: 34].
4.  **Graph Algorithms:**
    * **Dijkstra:** Computes shortest paths from the warehouse to all nodes.
    * **Prim's Algorithm:** Computes the Minimum Spanning Tree (MST) of the delivery network[cite: 37].

## Comparison of Strategies

| Problem | Strategy | Time Complexity | Domain | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Delivery Route Optimization | Recurrence, Greedy, DP, Graphs, TSP | Exponential (TSP), Polynomial (Greedy/DP) | Logistics | [cite_start]Integrates multiple algorithmic paradigms [cite: 122] |

### Insights and Trade-offs
* **Optimality vs. Speed:** The Brute-Force TSP guarantees the shortest path but has a factorial time complexity $O(n!)$. It works for this small dataset (4 nodes) but is intractable for large N.
* **Greedy Heuristics:** The Greedy approach for parcel selection is fast ($O(n \log n)$ due to sorting) but does not guarantee the absolute highest total value compared to a full Dynamic Programming Knapsack solution, though it is very efficient for real-time logistics.
* **MST vs. TSP:** The MST provides a way to connect all nodes with minimum wire length (e.g., cabling), but it does not provide a valid delivery cycle (tour) like TSP does.

## How to Run
1.  Install dependencies:
    ```bash
    pip install networkx matplotlib
    ```
2.  Open the Jupyter Notebook `delivery_route_optimization.ipynb`.
3.  Run all cells to generate the optimal route calculation and the visualization graph.
