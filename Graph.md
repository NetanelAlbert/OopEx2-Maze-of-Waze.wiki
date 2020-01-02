The Object [**Dgraph**](https://github.com/NetanelAlbert/OopEx2-Maze-of-Waze/blob/master/src/dataStructure/DGraph.java) is responsible for creating, changing & holding a graph.  
It using [Dnode](https://github.com/NetanelAlbert/OopEx2-Maze-of-Waze/blob/master/src/dataStructure/DNode.java) and [Dedge](https://github.com/NetanelAlbert/OopEx2-Maze-of-Waze/blob/master/src/dataStructure/DEdge.java) objects to creat vertexes and edges, And keeping the Dnodes in [HashMap](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html) with the node key as the HashMap key.

## main methods

### add node(node_data n)
add n as a new node of the graph.
attention: you can't add 2 nodes with the same key to the graph.

### connect(s, d, w)
add edge from s to d with w as weight w.
note: the graph is directed, so connect(s,d,w) != connect(d,s,w).

### removeNode(int k)
remove the node with key k (if exist) and all the edges that go from/to it.

### removeEdge(int src, int dest)
remove the edge that gose from src to dest (if exist).

