**This class represents an agent in the game.<br />
The agent in the game represents the moves on the graph.<br />
If an agent catches a Pokemon it gets points and starts to move faster.<br />
The grade at the end of the game is the sum of all agent's scores.**


| Features | Description    | 
|    :---:     |     :---:      |   
| id | Each agent has his own id number | 
| pos | 3D location on the graph | 
| speed | The speed of the agent| 
| curr_edge |Represents the current agent edge | 
| curr_node| Represents the current agent node | 
| curr_pokemon| Represents the current agent node | 
| gg| Represents the graph|
| value| The amount of points earned by the agent in chatching the Pokemons| <br />


| Methods        | Description    | 
|    :---:     |     :---:      |   
| CL_Agent| * | 
| update| updates the agent's parameters from data at the JSON file | 
| getSrcNode| Returns the the next dest of the CL_Agent| 
| toJSON |Returns the CL_Agent data as JSON format | 
| setMoney| sets the value parameter of the CL_Agent | 
| setNextNode| Sets the next dest of the CL_Agent | 
| setCurrNode|Sets the _curr_node parameter of the CL_Agent|
| isMoving| Returns true if the CL_Agent is moving| 
| toString|Returns a string represents a Pokemon|
| getID| Returns the _id parameter of the CL_Agent| 
| getLocation| Returns the _pos parameter of the CL_Agent |
| getValue| Returns the _value parameter of the CL_Agent |
| getNextNode| * |
| getSpeed| Returns the _speed parameter of the CL_Agent |
| setSpeed| Sets the _speed parameter of the CL_Agent |
| get_curr_pokemon| * |
| set_curr_pokemon| * |
| set_SDT| * |
| get_curr_edge| * |
| get_sg_dt| Returns the _sg_dt parameter of the CL_Agent |
| set_sg_dt| * |
| compareTo| * |