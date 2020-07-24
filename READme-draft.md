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
- Level management -- Create simple POJO to hold variable data for each level, including html text. Made it very easy to a) adjust each level and b) add new levels, since none of the game infrastructure or logic really had to change. 
- Moving objects parent class for sheep and goats -- taking advantage of ES6 sytax to set up prototypal inheritance with JavaScript. Had two classes that were very similar (sheep and goats), so used this moving objects parent class for shared functionality, simplified each individual class.
- Sheep move function taking friction into account (maybe + speeding up after collision with faster object) -- To simulate a more realistic game, implemented realistic collision resolution so that sheep move away from sheepdog faster than base speed when collided. Then applied friction to sheep movements above a certain speed to that they will always slow back down below a certain threshold. Result is that sheep speed up within a certain radius from the sheepdog, but then slow down again to their normal speed when they are far enough away. 
- collision checking for sprites using "hitboxes". Rect. for hay bale collision due to shape -- Used canvas rectangles and circles to create "hitboxes" around objects for collision detection. These aren't visible to the user. 

## Feature Backlog
* Different sheepdog options for selection prior to game start
* Additional levels with new obstacles 