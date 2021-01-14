**This class represents an agent in the game.<br />
The agent in the game moves during the game on the graph in order to eat Pokemones and collect points.<br />
If an agent catches a Pokemon he gets points and starts to move faster.<br />
The grade at the end of the game is the sum of all agent's scores.**<br />

![](https://media4.giphy.com/media/3owyphkFHWjHaLq1R6/giphy.webp?cid=ecf05e47eh6ql5is63y5x3pfa56gvavixz8g9oz7czc3qlzy&rid=giphy.webp)

## Features:<br /> 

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

## Methods:<br /> 

| Methods        | Description    | 
|    :---:     |     :---:      |   
| CL_Agent| * | 
| update| updates the agent's parameters from data at the JSON file | 
| toJSON |Returns the CL_Agent data as JSON format | 
| isMoving| Returns true if the CL_Agent is moving| 
| toString|Returns a string represents a Pokemon|
| compareTo| Sorts the agents according to their speeds (from high to low). |
| getID| Returns the _id parameter of the CL_Agent| 
| getLocation| Returns the _pos parameter of the CL_Agent |
| getValue| Returns the _value parameter of the CL_Agent |
| getNextNode| Return the next node which the CL_Agent moving towards. |
| getSpeed| Returns the _speed parameter of the CL_Agent |
| getSrcNode| Returns the the next dest of the CL_Agent| 
| get_curr_pokemon| Returns the current Pokemon the CL_Agent is moving towards |
| set_curr_pokemon| Sets the current Pokemon the CL_Agent is moving towards |
| get_curr_edge| Returns the current edge the CL_Agent is staing on. |
| setSpeed| Sets the _speed parameter of the CL_Agent |
| setMoney| sets the value parameter of the CL_Agent | 
| setNextNode| Sets the next dest of the CL_Agent | 
| setCurrNode|Sets the _curr_node parameter of the CL_Agent|
