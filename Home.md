# Welcome to the Pokemons game!
![](https://github.com/ElhaiMansbach/OOP_Ex2/blob/main/wiki_images/%D7%A4%D7%95%D7%A7%D7%9E%D7%95%D7%9F%20%D7%9C%D7%95%D7%92%D7%95.png)

**The project deals with the construction of the data structure Directed and weighted graph -
Which will be a platform for the game "Find the Pokémon".<br />
The game is divided into two parts:**<br />

## Part 1: Directed Weighted Graph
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
| setKey| ***************** | 
| toString| ************************ | 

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
| toString| ************************ | 
| equals| ************************ | 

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

## Part 2: The Pokemons game
## General Explanation
In the Pokemon game you have to manage a group of agents that their goal is to catch as many Pokemons as possible, before that time will run out.
The more Pokemon you catch, the more points you earn!
There are 24 different levels, with increasing difficulty.
The movement in the board is on a weighted directed graph, on which Pokemon are randomly scattered, which Agents can catch by moving close to them on the graph.

**1.MyFrame which extends the class : JFrame**
| Methods        | Description    | 
|    :---:     |     :---:      |   
| MyFrame |Constructor | 
| update | Update the Arena |

**2.MyPanel which extends the class : JPanel**
| Methods        | Description    | 
|    :---:     |     :---:      |   
| MyPanel|Constructor | 
| update| Update the arena during running | 
| updateFrame| Update the frame size and the graph | 
| paint| Paint all objects on the frame | 
| drawInfo| Draw the information about the game (level, time left, current score) on the game board | 
| drawGraph| Draw the graph on the game board|
| drawPokemons|Draw the pokemons on the game board| 
| drawAgants| Draw the agents on the game board | 
| drawNode| Draw the nodes of the graph and their id on the game board| 
| drawEdge| Draw the edges of the graph on the game board | 
| idPanel| Show a panel which ask the user to insert id| 
| levelPanel| Show a panel which ask the user to pick a level to play | 
| resultsPanel| Show a panel in the end of the game with the user results| 
| getGrade| Get the grade from the string that represents the game | 
| getMoves| Get the amount of moves from the string that represents the game |

## Ex2: class that represents the game strategy
| Methods        | Description    | 
|    :---:     |     :---:      |   
| run |Run the game | 
| init| Initialize the given game | 
| initWithoutFrame| Initialize the given game without show the frame | 
| moveAgants| Moves each of the agents along the edge, in case the agent is on a node the next destination (next edge) is chosen by an algorithm in NextNode method | 
| nextNode| Move the agents according to a wise algorithm. Each agent move to the closest pokemon which unselected by another agent. If the agent is closet to the highest valued edge and his speed is at most 4,the agent move to that edge instead. | 
 locateAgents| Locate the agents on the graph next to the highest valued pokemons |
| findPokemonSrc| Finds the node which we need to get in order to eat the pokemon | 
| nodeOfPokemons| Connects each pokemon to his edge source node |
| bestAdj| Finds the adjacent edge with the highest pokemon values | 
| closetPokemon| Finds the closet pokemon to the agent | 
| resetEdgesTag| Initializes all the edges to be unvisited | 
| edgeOfPokemon| Finds the edge on which the pokemon is located | 
| getPokemonOnEdge| Find the pokemon who stay on the given edge | 
| getMaxEdge| Find the edge with the highest value | 
| findClosetAgent| Find the closest agent to the highest valued edge | 
| distToPokemon| An auxiliary function that calculates the distance between an agent and a Pokemon | 


### How to play?
**Running the game through "Ex4_Client" class.**
* Enter your ID

![image](https://user-images.githubusercontent.com/74247437/102522989-a0ff5d80-409f-11eb-8c70-b5f20e829744.png)
* Choose the stage you want to play


![image](https://user-images.githubusercontent.com/74247437/102523433-34389300-40a0-11eb-8fd2-1072b0942d31.png)
* Start playing:

![image](https://user-images.githubusercontent.com/74247437/102534186-073fac80-40af-11eb-8569-60568ef88368.png)





