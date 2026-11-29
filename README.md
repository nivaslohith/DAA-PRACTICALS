# DAA-PRACTICALS

Practical - 01

Summary : Sorting is the process of arranging data in ascending or descending order. Bubble Sort compares adjacent elements, Selection Sort repeatedly selects the smallest element, and Insertion Sort places each element in its correct position. Merge Sort and Quick Sort use the divide-and-conquer approach to sort data efficiently.

Conclusion : Each sorting algorithm has its own advantages and limitations. Simple methods are suitable for small datasets, whereas Merge Sort and Quick Sort are generally more efficient for larger datasets. The choice depends on the data size and requirements.

Practical - 02

Summary : Linear Search checks each element sequentially until the required value is found. Binary Search repeatedly divides a sorted list into halves to locate the target element more quickly.

Conclusion : Linear Search is simple and works with both sorted and unsorted data, while Binary Search is faster for sorted data. Therefore, Linear Search suits small datasets, whereas Binary Search is preferable for large, sorted datasets.

Practical - 03

Summary : Heap Sort is a comparison-based sorting technique that creates a Max Heap and repeatedly extracts the largest element to arrange the data in ascending order. It sorts elements efficiently using very little additional memory.

Conclusion : Heap Sort was successfully implemented to arrange the given elements. It has a time complexity of \(O(n\log n)\) and is an effective choice for sorting data efficiently.

Practical - 04

Summary : The factorial of a given number was calculated using iterative and recursive approaches. Both methods return the same result, but they differ in their execution and memory usage.

Conclusion : The iterative approach generally requires less memory, whereas recursion offers a straightforward way to express the factorial calculation. Both methods have a time complexity of \(O(n)\).

Practical - 05

Summary : Dynamic Programming solves the Knapsack Problem by dividing it into smaller subproblems and storing their results for reuse. This helps determine the maximum value of items that can be selected within the given capacity.

Conclusion : Dynamic Programming provides an optimal solution to the Knapsack Problem by avoiding repeated calculations and reusing previously computed results. It helps maximize the total value while satisfying the capacity constraint.

Practical - 06

Summary : Chain Matrix Multiplication uses Dynamic Programming to evaluate different ways of multiplying a sequence of matrices. It identifies the multiplication order that requires the minimum number of scalar multiplications.

Conclusion : Dynamic Programming helps determine the most efficient order for matrix multiplication. By reducing unnecessary operations, it minimizes the computational effort and improves the efficiency of the solution.

Practical - 07

Summary : The Making Change Problem is solved using Dynamic Programming by calculating the minimum coins needed for smaller amounts and storing the results. These values are reused to determine the minimum number of coins required for the target amount.

Conclusion : Dynamic Programming solves the Making Change Problem efficiently by reusing previously calculated results. It helps obtain the minimum number of coins for a given amount while avoiding redundant computations.

Practical - 08

Summary : Graph traversal techniques are used to explore the vertices of a graph. BFS visits vertices level by level with the help of a queue, whereas DFS explores one path deeply before moving to another using recursion or a stack.

Conclusion : BFS and DFS are important algorithms for graph traversal. BFS can find shortest paths in unweighted graphs, while DFS helps explore connected components and solve various graph-related problems. Both techniques are useful for systematically visiting graph vertices.

Practical - 09

Summary : Prim’s Algorithm is a greedy method for constructing the Minimum Spanning Tree (MST) of a connected, weighted graph. It starts from a vertex and repeatedly chooses the lowest-weight edge connecting the existing tree to an unvisited vertex.

Conclusion : Prim’s Algorithm successfully builds a Minimum Spanning Tree with the minimum total edge weight. It is useful in network construction and other applications that require connecting all vertices at the lowest possible cost.

Practical - 10

Summary : Kruskal’s Algorithm constructs a Minimum Spanning Tree (MST) by arranging edges in increasing order of weight and choosing edges that do not create cycles. The Python implementation uses the Union-Find technique to connect all vertices efficiently.

Conclusion : Kruskal’s Algorithm was implemented successfully in Python to obtain a Minimum Spanning Tree with a total cost of 19. It demonstrates how greedy techniques can be used to establish connected networks with minimum overall cost.

Practical - 11

Summary : This program implements the Floyd–Warshall Algorithm using Python to find the shortest distances between all pairs of vertices in a graph. It checks different paths and finds the shortest distance between vertices.

Conclusion : Through this practical, I learned how the Floyd–Warshall Algorithm works and how to find the shortest distances between vertices in a graph. This practical helped me improve my understanding of graph algorithms and pathfinding.

Practical - 12

Summary : The Travelling Salesman Problem (TSP) is implemented in Python using the Brute Force approach. The program finds the shortest possible route that visits every city exactly once and returns to the starting city. It calculates the total cost of all possible routes and identifies the minimum-cost path.
