# Part 1: Directed Weighted Graph
### General Explanation
In this project I implemented algorithms for developing a data structure into an directed weighted graph.<br />
After the data structure implementation, I implemented a bunch of algorithms on the graph including the ability to duplicate the graph, check connectivity, add node/edge, remove node/edge, check edge's weight and calculate the shortest path between source and destination nodes.

**1. Nodes which implements the interface : node_data**<br />
| Methods        | Description    | 
|    :---:     |     :---:      |   
| getKey | Returns the key (id) associated with this node | 
| getLocation | Returns the location of this node, if none return null | 
| setLocation | Allows changing this node's location | 
| getWeight |Returns the weight associated with this node | 
| setWeight | Allows changing this node's weight | 
| getInfo | Returns the remark (meta data) associated with this node|
| setInfo| Allows changing the remark (meta data) associated with this node| 
| getTag| Returns the tag associated of the node| 
| setTag| Allows setting the "tag" value for temporal marking an node - common practice for marking by algorithms| 
| setKey| Allow setting the node_data's key | 
| toString| function that represents the node as a string | 

**2.EdgeData which implements the interface : edge_data**<br />
| Methods        | Description    | 
|    :---:     |     :---:      |   
| getSrc | The id of the source node of this edge | 
| getDest | The id of the destination node of this edge | 
| getWeight | Return the weight of this edge (positive value) | 
| getInfo | Returns the remark (meta data) associated with this edge | 
| setInfo | Allows changing the remark (meta data) associated with this edge| 
| getTag |  Returns the tag associated of the edge|
| setTag| This method allows setting the tag of the edge | 
| toString| function that represents the edge as a string | 
| equals| function that checks the equality of edges by all their fields | 

**3.DWGraph_DS which implements the interface : directed_weighted_graph**<br />
| Methods        | Description    | 
|    :---:     |     :---:      |   
| getNode | Returns the node_data by the node_id | 
|  getEdge | Returns the data of the edge (src,dest), null if none | 
| addNode | Adds a new node to the graph with the given node_data | 
| connect | Connects an edge with weight w between node src to node dest | 
| getV | This method returns a pointer (shallow copy) for the collection representing all the nodes in the graph | 
| getE| This method returns a pointer (shallow copy) for the collection representing all the edges getting out of the given node(all the edges starting (source) at the given node)|
| removeNode| Deletes the node (with the given ID) from the graph - and removes all edges which starts or ends at this node| 
| removeEdge| Deletes the edge from the graph| 
| nodeSize| Returns the number of vertices (nodes) in the graph| 
| getMC| Returns the Mode Count - for testing changes in the graph | 
| getNodes | Return the hashmap that contains all the nodes | 
| getEdges | Return the hashmap that contains all the edges | 

**4.DWGraph_Algo which implements the interface : dw_graph_algorithms**<br />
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
| Json2Graph| Convert a string to a graph | 