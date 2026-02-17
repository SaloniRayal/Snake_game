# Snake_game
A desktop-based Snake Game built using Java to strengthen advanced programming concepts and object-oriented design. The game features real-time movement, food spawning, score tracking, collision detection, and game restart functionality.
Logical Used: 
1.	The snake’s movement is controlled through keyboard events using KeyListener.
2.	The game updates continuously using a Timer from javax.swing.Timer, which controls the refresh rate.
3.	Collision detection logic checks if the snake hits the wall or itself.
4.	Random positions for food are generated using the Random class.
5.	Graphics are drawn using the paintComponent() method in the JPanel class.

Formula/Concept:
•	Game Area: A grid or coordinate plane on which the snake moves.
•	Score: Increases by +10 (or any set value) whenever the snake eats food.
•	Speed: Controlled by the timer delay; lower delay means faster movement.
•	Collision:
o	If head coordinates == food coordinates → increase snake length + score.
o	If head coordinates == boundary or body coordinates → Game Over.

•	Implementation Steps:
1.	Design the Game Frame – Create a main window using JFrame.
2.	Create the Game Panel – Use JPanel for drawing and controlling the game.
3.	Initialize Snake and Food – Define arrays or lists for snake coordinates and generate random food positions.
4.	Handle Movement – Implement direction control using KeyListener.
5.	Detect Collisions – Check boundary and self-collision conditions.
6.	Update and Repaint – Use Timer to repeatedly call repaint() for smooth animation.
7.	Display Score and Game Over Message – Show results when the game ends.


