# Part 2: The Pokemons game
![image](https://user-images.githubusercontent.com/74247437/102715721-0fcaf980-42e0-11eb-9710-dfc06badde92.png)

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

![image](https://user-images.githubusercontent.com/74247437/102715552-eeb5d900-42de-11eb-86e8-ae738f041e05.png)

