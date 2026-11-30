
# Mini-Courier Planner

## 1. Project Overview

Mini-Courier Planner is a Python-based courier management system that uses Design and Analysis of Algorithms to prioritize parcels, optimize vehicle loading, calculate shortest paths, and generate an efficient delivery route.

The system integrates four major algorithms:
- Merge Sort
- 0/1 Knapsack using Dynamic Programming
- Dijkstra's Shortest Path Algorithm
- Nearest Neighbor TSP Approximation

## 2. Project Objectives

- Prioritize parcels according to priority and delivery deadline.
- Select valuable parcels within the vehicle's weight capacity.
- Represent delivery locations as a weighted graph.
- Calculate shortest paths between delivery locations.
- Generate a delivery route that visits selected destinations and returns to the warehouse.
- Analyze algorithm performance using different input sizes.

## 3. Technologies Used

- Programming Language: Python
- Data Storage: JSON
- Visualization: Matplotlib
- Data Structures: Lists, Dictionaries, Graphs, Priority Queues
- Algorithms: Sorting, Dynamic Programming, Greedy, Graph Algorithms

## 4. Project Structure

```text
Mini-Courier-Planner/
│
├── main.py
├── README.md
├── DESIGN.md
│
├── data/
│   ├── parcels.json
│   └── locations.json
│
├── algorithms/
│   ├── sorting.py
│   ├── knapsack.py
│   ├── dijkstra.py
│   └── tsp.py
│
├── modules/
│   ├── parcel_manager.py
│   └── route_manager.py
│
├── tests/
│   ├── test_sorting.py
│   ├── test_knapsack.py
│   ├── test_dijkstra.py
│   ├── test_tsp.py
│   ├── performance_test.py
│   └── generate_charts.py
│
└── results/
    ├── merge_sort_performance.png
    ├── knapsack_performance.png
    ├── dijkstra_performance.png
    └── tsp_performance.png
```

## 5. Algorithms and Complexity

| Algorithm | Purpose | Time Complexity |
|---|---|---|
| Merge Sort | Parcel prioritization | O(n log n) |
| 0/1 Knapsack | Optimal parcel selection | O(n × W) |
| Dijkstra | Shortest path calculation | O((V + E) log V) |
| Nearest Neighbor TSP | Delivery route approximation | O(V(V + E) log V + V²) |

Where:
- n = Number of parcels
- W = Vehicle capacity
- V = Number of graph vertices
- E = Number of graph edges

## 6. Sample Dataset

### Parcels

The sample dataset contains five parcels with different weights, priorities, deadlines, and values.

Vehicle capacity: 10 kg.

### Delivery Locations

The delivery network contains:
- W: Warehouse
- A, B, C, D, E: Customer locations

Roads are represented as an undirected weighted graph.

## 7. How to Run the Project

### Step 1: Install Python

Install Python 3.10 or later.

### Step 2: Open the project directory

```powershell
cd D:\Mini-Courier-Planner
```

### Step 3: Run the main program

```powershell
python main.py
```

### Step 4: Run algorithm tests

```powershell
python -m tests.test_sorting
python -m tests.test_knapsack
python -m tests.test_dijkstra
python -m tests.test_tsp
```

### Step 5: Run performance tests

```powershell
python -m tests.performance_test
```

### Step 6: Generate performance charts

Install Matplotlib if necessary:

```powershell
python -m pip install matplotlib
```

Then execute:

```powershell
python -m tests.generate_charts
```

The charts are saved in the results directory.

## 8. Sample Output

The integrated program performs:

1. Parcel prioritization.
2. Optimal package selection.
3. Delivery graph construction.
4. Shortest path calculation.
5. Optimized delivery route generation.
6. Performance analysis.

For the supplied sample dataset:

- Selected parcels: P101, P102, P104
- Total selected weight: 10 kg
- Total selected value: 230
- Delivery route distance: 16 km

The route is calculated using shortest paths between destinations and the Nearest Neighbor heuristic.

## 9. Performance Analysis

The project evaluates algorithm execution times using multiple input sizes.

Parcel input sizes:
100, 500, 1000, 2000, 5000

Graph input sizes:
10, 20, 40, 80 locations

Four performance charts are generated:

- Merge Sort Performance
- Knapsack Performance
- Dijkstra Performance
- Nearest Neighbor TSP Performance

Execution times depend on the computer and system load.

## 10. Limitations

- The system uses a sample dataset.
- Vehicle capacity is fixed at 10 kg in the main program.
- The Nearest Neighbor algorithm provides an approximate route and does not guarantee the globally shortest TSP tour.
- The system does not currently use live GPS tracking.
- Delivery deadlines are used for sorting, not for time-window feasibility checking.

## 11. Conclusion

Mini-Courier Planner demonstrates the practical application of sorting, dynamic programming, greedy algorithms, and graph algorithms in courier logistics.

It combines parcel prioritization, optimal package selection, shortest path calculation, and route planning into one integrated Python application.
