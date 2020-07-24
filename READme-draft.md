# Sheep on the Lam

Play the game [here](https://benrose207.github.io/SheepOnTheLam)!

## About
Sheep on the Lam is a browser-based game in which the user, a sheepdog, has to herd sheep back into their pasture before the time runs out. As the user progresses through the levels, they are presented with additional challenges, such as more sheep, obstacles around which they need to maneuver, and/or other animals that need to be herded separately. Instructions are simple, but the sheep might not be as compliant as you hope!

The game was inspired by my childhood growing up with sheep in Maine.

## Technologies
This project was built using:
* JavaScript ES6
* CSS3
* HTML5 Canvas

## How to Play
The sheep have gotten out of their pasture! As the sheepdog, your goal is to herd all the loose sheep back into their pasture before the timer runs out. Move around the field using the arrow keys; sheep will respond by running away from you, so make sure you're herding them in the right direction. Until all the sheep are back in their pasture, the gate in the fence remains open, so keep an eye out for sheep sneaking back into the field!

Once you have herded all the sheep back into the pasture, you will be presented with a brief message outlining what to expect for the next level of the game. Examples of additional levels include: more/faster sheep, hay bales around which you'll need to navigate, and goats that need to be herded into a separate pen. Despite the different challenges, the goal for every level remains the same -- herd everyone back into their pasture before the time is up! 

## Feature Highlights
- Level management
- Ensure new object position function when spawning -- reused across objects.
- Moving objects parent class for sheep and goats
- Sheep move function taking friction into account (maybe + speeding up after collision with faster object)
- collision checking for sprites using "hitboxes". Rect. for hay bale collision due to shape

## Feature Backlog
* Different sheepdog options for selection prior to game start
* Additional levels with new obstacles 