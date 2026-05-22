## Bonus Task: Dijkstra Algorithm

I implemented Dijkstra’s Algorithm to find the shortest path from one starting vertex to all other vertices in the graph.

The graph was extended to support weighted edges.  
Each edge now stores a weight value, which represents the cost between two vertices.

The starting vertex in this project is vertex 0.

---

## Weighted Graph

The weighted adjacency list:
0 -> 1(4) 2(2)
1 -> 0(4) 2(1) 3(5)
2 -> 0(2) 1(1) 3(8)
3 -> 1(5) 2(8) 4(3)
4 -> 3(3)Example:
0 -> 1(4)means:

- vertex 0 is connected to vertex 1
- the weight (cost) is 4

---


## How Dijkstra's Algorithm Works

Dijkstra’s Algorithm works step by step.  
The algorithm always chooses the vertex with the smallest current distance.

At the beginning:
0 = 0
1 = ∞
2 = ∞
3 = ∞
4 = ∞Vertex 0 becomes 0 because it is the starting vertex.  
All other vertices are infinity because the program still does not know the shortest path to them.

---

## Step 1

The algorithm starts from vertex 0.

From vertex 0:
0 -> 1 = 4
0 -> 2 = 2So distances become:
0 = 0
1 = 4
2 = 2
3 = ∞
4 = ∞Vertex 0 is marked as visited.

---

## Step 2

Now the algorithm chooses the unvisited vertex with the smallest distance.

Vertex 2 has distance 2, so it is selected next.

From vertex 2:
2 -> 1 = 1
2 -> 3 = 8New path to vertex 1:
0 -> 2 -> 1
2 + 1 = 3This is better than the old distance 4, so vertex 1 becomes 3.

New path to vertex 3:
0 -> 2 -> 3
2 + 8 = 10Distances now:
0 = 0
1 = 3
2 = 2
3 = 10
4 = ∞Vertex 2 is marked as visited.

---

## Step 3

Now the smallest unvisited distance is vertex 1 with distance 3.

From vertex 1:
1 -> 3 = 5New path:
0 -> 2 -> 1 -> 3
2 + 1 + 5 = 8This is better than the previous distance 10, so vertex 3 becomes 8.

Distances now:
0 = 0
1 = 3
2 = 2
3 = 8
4 = ∞Vertex 1 is marked as visited.

---

## Step 4

Now vertex 3 has the smallest distance.

From vertex 3:
3 -> 4 = 3New path:
0 -> 2 -> 1 -> 3 -> 4
2 + 1 + 5 + 3 = 11So vertex 4 becomes 11.

Distances now:
0 = 0
1 = 3
2 = 2
3 = 8
4 = 11Vertex 3 is marked as visited.

---

## Step 5

Finally, vertex 4 is visited.  
All vertices are now processed, so the algorithm stops.

Final shortest distances:
0 -> 0 = 0
0 -> 1 = 3
0 -> 2 = 2
0 -> 3 = 8
0 -> 4 = 11---

## Time Complexity

The time complexity is:
O(V²)where V is the number of vertices.

This implementation uses arrays and simple loops to find the minimum distance vertex.

---

## Space Complexity

The space complexity is:
O(V + E)where:

- V = number of vertices
- E = number of edges

The graph stores vertices and weighted edges in adjacency lists.

---

## Conclusion

Dijkstra’s Algorithm is useful when edges have different costs and we need to find the cheapest path between vertices.
