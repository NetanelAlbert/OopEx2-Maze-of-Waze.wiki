The object [**Graph_Algo**](https://github.com/NetanelAlbert/OopEx2-Maze-of-Waze/blob/master/src/algorithms/Graph_Algo.java) is holding a [Dgraph](https://github.com/NetanelAlbert/OopEx2-Maze-of-Waze/blob/master/src/dataStructure/DGraph.java) object, save/init to/from a file and responible of doing some algoritms on it as described below.

## The Algorithms methods

### isConnected()
The method will return true iff the grap is [strongly connected](https://en.wikipedia.org/wiki/Strongly_connected_component).  
The method uses the [Kosaraju’s DFS Algoritm](https://en.wikipedia.org/wiki/Kosaraju%27s_algorithm) and it complexity is O(V+E)

### shortestPathDist(int src, int dest)
returns the weighted shortest distance from src to dest. in other words, it's the amalles sum of the weights of the edges the connect src to dest.  
The method uses [Dijkstra's Shortest Path First algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) and the complexity is O(E+V*logV)

### shortestPath(int src, int dest)
Finds the shortest path and return a list of all the nodes that the path is going throgh, include src & dest.

### TSP(List<Integer> targets)
It's **NOT** the known [TSP](https://en.wikipedia.org/wiki/Travelling_salesman_problem) problem, but it's a similar problem. It computes a relatively short path which visit each node in the targets List.  
It can visit a node more than once, and there is no need to return to source node - just a simple path going over all nodes in the targets list.  
The function will calculate the **shortestPath** from the firs to the second, remove all the nodes that was visited in this path, an continue to the 3rd and so on.  
The complexity is O(n*(E+V*logV)) (where n is targets size) in extrimly worth case, but average case is much faster.