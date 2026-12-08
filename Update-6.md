New additions: Converted the player and the player's bullet to object-oriented code, added methods to the existing classes, made some further improvements to the code and added the bonus invader.
Finishing the object-oriented code
Since my last update, I have finished converting the main objects in the game to use object-oriented programming. I now have five classes, which are Player, PlayerBullet, Invader, InvaderBullet and Barrier.

Initially, I was mainly using classes as a way of storing information about individual objects. However, I have since added methods to each of the classes so that they can also carry out some of the functions that were previously handled in the main game loop.

For example, I added a method to the player class called gainScore(), which increases the player's score and checks whether they have earned an extra life. I also added a method called updateText(), which updates the score or lives displayed on the screen.

[INSERT CODE SNIPPET – Lines 6–25 showing the Player class.]

One example of where using methods has made my code considerably simpler is the barriers. Previously, I had two almost identical sections of code that handled damage to the barriers. One was for when the player hit a barrier and the other was for when an invader hit one.

I have now created a method called takeDamage() within the barrier class, which can be called in either situation. This also means that if I want to change how barriers take damage in the future, I only have to change the code in one place.

[INSERT CODE SNIPPET – Lines 68–76 showing the Barrier class, followed by lines 260–264 and 304–308 showing where the method is called.]
Improving the player's bullet
In previous versions of the game, I used the position of the player's bullet to determine whether or not it was active. If its x-coordinate was equal to the width of the screen, the game would consider it inactive and allow the player to fire again.

Although this worked, it was a slightly awkward way of doing things. Now that the player's bullet has its own class, I have given it a Boolean attribute called active, which is set to either True or False.

This makes it much clearer when reading the code whether the bullet is currently in use. I have also given it its own move() method.

[INSERT CODE SNIPPET – Lines 26–35 showing the PlayerBullet class and lines 210–216 showing how the bullet is activated.]
Improving movement accuracy
Another change I made was to the way the positions of moving objects are calculated.

As Pygame's Rect objects store their coordinates as integers, rounding an object's movement every frame can result in it moving at a different speed from the one intended.

For example, if an object is supposed to move at 70 pixels per second and the game is running at 60 frames per second, it should move approximately 1.17 pixels per frame. If this is rounded to one pixel every frame, the object will actually move at 60 pixels per second.

To get around this, I store the position separately as a float and only round it when updating the position of the hitbox. This means that the decimal part of the movement is carried over to the next frame.

I have used this approach for the player, the main invader fleet and both types of bullet.

[INSERT CODE SNIPPET – Lines 55–67 showing the InvaderBullet class and its move() method.]
Further improvements to the extra-life system
I have also improved my solution to the bug that caused the game to crash after the player had earned all three extra lives.

My previous solution was to add an extremely large number to the end of the list of score thresholds, on the assumption that nobody would play the game for long enough to reach it.

While this solved the immediate problem, I realised that it would make considerably more sense to simply check whether there were any items left in the list before trying to access the first one.

I have now made this change and removed the unnecessary fourth score threshold.

[INSERT CODE SNIPPET – Lines 12–18. If this has already been included in Update 4, refer back to it instead.]
Adding the bonus invader
The final feature I added was the bonus invader, which occasionally travels across the top of the screen and gives the player 100 points if they manage to hit it.

Like the regular invaders firing at the player, the appearance of the bonus invader is determined by a randomly generated number. However, I also added an eight-second cooldown to prevent bonus invaders from appearing too frequently.

Once the cooldown has finished, there is a 1 in 1,800 chance of the bonus invader appearing each frame, provided there isn't already one on the screen.

When it appears, it moves from right to left until it either reaches the other side of the screen or is destroyed by the player.

[INSERT CODE SNIPPETS – Lines 179–183 showing the variables, lines 275–281 showing the spawning system and lines 288–292 showing the movement.]
Progress so far
Although converting the game to object-oriented programming has taken quite a bit of work, I am much happier with the way the code is organised. It is easier to keep track of the information relating to each object, and I have been able to remove several sections of unnecessary or repeated code.

If I were to make another game using Python, I would probably use object-oriented programming from the start, as this would save me having to go back and change large sections of the code later on.

I have now implemented all the features that I had planned on my Kanban board. My next step is to carry out some final testing, resolve any remaining bugs and review the game against the original assignment requirements.

[INSERT UPDATED KANBAN BOARD]