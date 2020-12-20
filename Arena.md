**This class represents the arena of the game.**

## Features: <br />
| Features | Description    | 
|    :---:     |     :---:      |   
| gg| Represents the game graph| 
| agents| Represents the agents in the game| 
| pokemons| Represents the Pokemons in the game| 
| game| Represents the game server| <br />
| info| Represents the game information | <br />

## Methods: <br />
| Methods        | Description    | 
|    :---:     |     :---:      |   
| Arena| Constructors| 
| json2Pokemons| Returns the list of Pokemons parameters that were created from the JSON file |
| updateEdge| Updates the Pokemon edge |
| isOnEdge(geo_location p, geo_location src, geo_location dest)| Makes sure that the Pokemon is on the edge |
| isOnEdge(geo_location p, int s, int d, directed_weighted_graph g)| Makes sure that the Pokemon is on the edge |
| isOnEdge(geo_location p, edge_data e, int type, directed_weighted_graph g)| Makes sure that the Pokemon is on the edge |
| GraphRange| Returns the range of the graph that was received |
| w2f| Returns the graph frame Range2Range |
| getAgents| Returns the _agents parameter of the Arena |
| getPokemons| Returns the _pokemons parameter of the Arena |
| getGraph| Returns the _gg parameter of the Arena |
| get_info| Returns the _info parameter of the Arena |
| getAgents| Return a lists contains all agents in the game |
| getGame| Retrurn a reference to the game server |
| set_info| Sets the information about the game |
| setPokemons| Sets the _pokemons parameter of the Arena |
| setAgents | Sets the _agents parameter of the Arena |
| setGraph| Sets the _gg parameter of the Arena |
<br />
