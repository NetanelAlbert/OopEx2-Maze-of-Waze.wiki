The [GraphGui](https://github.com/NetanelAlbert/OopEx2-Maze-of-Waze/blob/master/src/gui/GraphGui.java) is using [Graph](https://github.com/NetanelAlbert/OopEx2-Maze-of-Waze/wiki/Graph) and [Algorithms](https://github.com/NetanelAlbert/OopEx2-Maze-of-Waze/wiki/Algorithms) methodes, to let the user show graphs and operate algorithems.  
It extends [JFram](https://docs.oracle.com/javase/7/docs/api/javax/swing/JFrame.html) and add some mthodes to late the user more options as:  
 - **Painting** nodes and edges.  
 - **Save** the current graph in a file.  
 - **Load** another graph from a file.  
 - **Remove** a saved graph file.

Note: the JFrame coordinates are non negativ integers, and the MenuBar takes a 50 pixels, so the Nodes coordinates should be:  
0 < X < 700,
50 < Y < 500

![file menu](https://i.imgur.com/d3SWsz4.png)

![algo menu](https://i.imgur.com/mp4NGwQ.png)

![shortest path example](https://i.imgur.com/EjkhGko.png)