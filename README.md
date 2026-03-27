📌 Greedy Best First Search Implementation
👩‍💻 Author

SHRAVANI P. DESHPANDE

📚 AIML LCA 2
🧠 Problem Statement

Implement the Greedy Best First Search (GBFS) algorithm and visualize the path obtained.

📖 Overview

Greedy Best First Search is an informed search algorithm that selects the node that appears to be closest to the goal using a heuristic function. It prioritizes nodes based only on heuristic values, ignoring the cost taken to reach the node.

This project demonstrates:

Implementation of Greedy Best First Search
Use of heuristic values
Graph representation
Visualization of traversal path
⚙️ Technologies & Libraries Used
Python
heapq → for priority queue
networkx → for graph creation
matplotlib → for visualization
📂 Project Structure
Greedy-BFS/
│── gbfs.py
│── README.md
🔍 Algorithm Explanation

Greedy Best First Search works as follows:

Start from the initial node
Select the node with the lowest heuristic value
Expand that node and add its neighbors to the priority queue
Repeat until the goal node is reached

👉 It is called greedy because it always chooses the node that looks best at the moment.

🧩 Graph Representation

The graph is represented using a dictionary:

graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': ['G'],
    'F': [],
    'G': []
}
📏 Heuristic Values

Each node has an estimated distance to the goal:

heuristic = {
    'A': 6,
    'B': 4,
    'C': 5,
    'D': 3,
    'E': 2,
    'F': 4,
    'G': 0
}
🚀 Implementation
import heapq

def greedy_best_first_search(graph, start, goal):
    visited = set()
    priority_queue = []

    heapq.heappush(priority_queue, (heuristic[start], start))
    path = []

    while priority_queue:
        h, current = heapq.heappop(priority_queue)

        if current not in visited:
            visited.add(current)
            path.append(current)

            if current == goal:
                return path

            for neighbor in graph[current]:
                if neighbor not in visited:
                    heapq.heappush(priority_queue, (heuristic[neighbor], neighbor))

    return path
▶️ How to Run
Install required libraries:
pip install networkx matplotlib
Run the Python file:
python gbfs.py
📌 Output
Path found using Greedy Best First Search:
['A', 'B', 'E', 'G']
📊 Visualization
Nodes are displayed in light blue
Final path is highlighted in red

This helps in understanding how the algorithm selects nodes based on heuristic values.

✅ Advantages
Simple and fast
Works well when heuristic is accurate
❌ Limitations
Does not guarantee shortest path
Depends heavily on heuristic quality
🧠 Conclusion

This project successfully demonstrates the working of Greedy Best First Search. The algorithm efficiently finds a path to the goal by always expanding the most promising node based on heuristic values. Visualization further enhances understanding of the traversal process.

📎 Future Scope
Compare with A* algorithm
Add weighted graphs
Improve heuristic functions
