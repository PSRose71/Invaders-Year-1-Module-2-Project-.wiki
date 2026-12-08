As of this being posted, I have almost finished with the final update for the game. As such, I thought it would be a good idea to go back over everything I did and explain my thought process for all of it.  

**Update 2**  
* Q: Why did you decide to use an array to organise the invaders on the screen?  
A: I was using the movement prototype provided in READ: 11.4 as a base to figure out how to start making everything. It ended up working out because I don't know how I would do many things in this project without the collidelist function.
* Q: What happens if you change the number of rows or columns of the invader array?  
A: Changing the number of columns works just fine, but making more rows than the amount of items in invaderTypes will crash the game.
* Q: How did you ensure all the invaders moved together?  
A: The function that handles moving them is called on each invader in the list one at a time each frame. Ergo, none of the invaders will step out of line.
* Q: Why did you choose to use collidelist for collision detection?  
A: I already had a list to store the invaders, and they happened to use rect objects, so I knew I had to use collidelist to make collision detection easier on myself.
* Q: What caused the crash when an invader was shot?  
A: Deleting an object from a list while the list is being searched through with a for loop causes an index error.  

**Update 3**
* Q: What was the cause of the problem from last update where the top-left invader couldn't be destroyed?  
A: I misunderstood how collidelist worked. It does not return 0 when nothing is hit, it returns -1. And when something is hit, it returns that object's index in the list. As such, the top-left invader - having an index of 0 in the list - would return 0 when it was hit, which would make the game think nothing was being hit due to how I had set up the code.
* Q: How did you make the invaders fire at random?  
A: I made it so that the game picks a random number from 1 to fireRate every frame, with fireRate defaulting to 100. If that number was 1, the game would pick one of the first 21 invaders in the fleet at random and cause them to fire a bullet. The only reason the first 21 can fire specifically is because octopus invaders do not fire, and when a wave starts the first 21 invaders are all of the non-octopus ones.
* Q: Why did you pick the point thresholds for gaining extra lives that you did?  
A: It's actually because of an arcade-style platformer called Annalynn, where you get an extra life when you reach 2000, 8000 and 16000 points. The total points you get from destroying an entire wave of invaders is 700, and 700 is 35% of 2000, so I used 35% of the values for Annalynn's extra life system.
* Q: How does the game recognise when all the invaders have been destroyed?  
A: After any invader is destroyed, the game checks the length of the list with the invaders in it. If it is empty, the list is recreated in exactly the same way as it is at the start of the game.

**Update 4**
* Q: How did you increase the speed of the invaders as their numbers decreased?  
A: Whenever you destroy an invader, a variable (default 2) decreases by 1. If that variable hits zero, it resets to what it was at the start and the fleet's speed is increased by 1, permanently. I chose 1 speed every 2 invaders because the fleet's base speed is 70, and there are 35 invaders each wave, so after four waves the fleet should have doubled in speed.
* Q: How does the game retrieve the previous high score?  
A: The game takes a number stored in a .txt file and stores it in the highscore variable at the start of the game, and at the end of the game that variable is checked against the player's score. If it is lower, the player's score overwrites the contents of the .txt file.
* Q: How did you keep track of each barrier's health?  
A: Since the barriers are object-oriented, as well as having a rect for their hitbox, they have a property that stores their health. This starts at 10 and decreases by 1 every time they get hit. I made sure both the player and invader bullets would trigger the function that causes the barriers to take damage.
* Q: Why did the game crash when destroying the first invader of the fifth wave?  
A: I messed up in writing! It was actually the first invader of the NINTH wave, and it happened because the game would check the first index of the list that stored the extra life thresholds, which get deleted as they are met. Once wave 9 started, you would have 5400 points and the list would be empty, which was what caused the crash.

**Update 5**
* Q: Why did you decide to restructure your code?  
A: Object-oriented programming is simply something I have not tried yet, especially the part where you add functions directly to an object. I use GameMaker, so usually I have to write scripts on their own and call them through instances.
* Q: What was difficult about converting the game to OOP?  
A: The hardest thing about converting the game to object-oriented programming was remaking the collidelist sections. Since the fleet of invaders was no longer a list of rects, I had to look up how I would have the collidelist sections work, to varying degrees of success.
* Q: How did you establish the game still worked after the conversion?  
A: Extensive testing at the end of each converted bit of the code. Extensive is in air quotes because usually I only encountered one or two bugs, most of which were caused by things I forgot to convert.