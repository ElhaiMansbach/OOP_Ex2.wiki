**DWGraph_Algo which implements the interface : dw_graph_algorithms**<br />

The DWGraph_Algo object contains a graph to activate the algorithms on.<br />

## Methods: <br/>

| Methods        | Description    | 
|    :---:     |     :---:      |   
| init|Init the graph on which this set of algorithms operates on | 
| getGraph| Return the underlying graph of which this class works | 
| copy| Compute a deep copy of this weighted graph | 
| isConnected| Returns true if and only if (iff) there is a valid path from each node to each other node | 
| shortestPathDist| returns the length of the shortest path between src to dest | 
| shortestPath| Returns the the shortest path between src to dest - as an ordered List of nodes src--> n1-->n2-->...dest|
| save| Saves this weighted (directed) graph to the given file name - in JSON format| 
| load| This method load a graph to this graph algorithm | 
| bfs|Checking whether the graph is Connectivity - does breadth traversal across the graph and marks the nodes it visited | 
| getTranspose| Transposes the original graph| 
| findMinNode| Finds the node with the minimum weight and removes it from the queue | 
| Json2Graph| Convert a string to a graph | <br/>

**The algorithms represenets the startegy of the game can be found in Ex2 class.**