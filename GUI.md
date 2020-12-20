The GUI of the game is implemented in 2 classes:<br/>

These classes represent a GUI class to present the game, using JFrame and JPanel. 

## MyPanel which extends the class - JPanel:
The main GUI frame class - is responsible to draw the game, utilizes the classes from the util folder.<br/>
The frame will represent the graph, pokemons, the moving agents, level, timer to the end of the game and the total score. <br/>
The panel is made up of a text box for entering the id, a popup menu to choose the level (0-23) and option to login.<br/>
closing the panel will terminate the program.<br/>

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


## MyFrame which extends the class - JFrame:
In this class we define the frame on which the panel and the arena game are presented.<br/>

| Methods        | Description    | 
|    :---:     |     :---:      |   
| MyFrame |Constructor | 
| update | Update the Arena |

