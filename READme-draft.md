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

### ES6 Classes and Inheritance
I used ES6 classes and and import/export syntax throughout this project to cleanly separate game and object logic. In particular, I took advantage of the ES6 class implementation of JavaScript's prototypal inheritance in setting up my Sheep and Goat classes. Since these two game objects share many similar variables and functions, I created a parent class (`MovingObject`) and then set up Sheep and Goat classes that extended this class, and held any functions or variables that were not shared. This allowed for DRYer code, and easier maintenance of both classes. 

[ insert code snippet here ] 

### Simulating Sheep Response to Sheepdog
One challenge of creating this game was to at least approximate some realistic interactions between the animals in the game. In the case of the the sheep's interaction with the sheepdog, I wanted to have the sheep respond to the sheepdog's proximity by "running away" from it, but then slowing back down a more standard speed once they were no longer close. 

[ insert GIF of sheep movement from level 1 here ]

In order to achieve this effect, I started by implementing realistic collision interactions between the sheep and the sheepdog. When the two objects in the game "collide" the sheep responds by moving away from the sheepdog at a faster pace, as the dog is moving faster than the sheep. However the key to solving this problem was adding an additional "friction" variable to the sheep objects. With this established, I updated my `move()` function for sheep objects so that any time the sheep's velocity was over a certain threshold, the friction variable would be applied until their velocity was at or below the threshold. 

[ insert code snippet here ]

Ultimately, this had the desired effect -- the sheep sped up upon "colliding" with the sheepdog, but then begin to slow back down to their baseline speed as soon as they are no longer colliding. 

### Game Level Management
- Level management -- Create simple POJO to hold variable data for each level, including html text. Made it very easy to a) adjust each level and b) add new levels, since none of the game infrastructure or logic really had to change. 

- collision checking for sprites using "hitboxes". Rect. for hay bale collision due to shape -- Used canvas rectangles and circles to create "hitboxes" around objects for collision detection. These aren't visible to the user. 

## Feature Backlog
* Different sheepdog options for selection prior to game start
* Additional levels with new obstacles 