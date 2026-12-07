As of this being posted, I have almost finished with the final update for the game. As such, I thought it would be a good idea to go back over everything I did and explain my thought process for all of it.  

**Update 2**  
* Q: Why did you decide to use an array to organise the invaders on the screen?  
A: I was using the movement prototype provided in READ: 11.4 as a base to figure out how to start making everything. It ended up working out because I don't know how I would do many things in this project without the collidelist function.
* Q: What happens if you change the number of rows or columns of the invader array?  
A: Changing the number of columns works just fine, but making more rows than the amount of items in invaderTypes will crash the game.
* Q: How did you ensure all the invaders moved together?  
A: The function that handles moving them is called on each invader in the list one at a time each frame. Ergo, none of the invaders will step out of line.
* Q: Why did you choose to use collidelist?  
A: I already had a list to store the invaders, and they happened to use rect objects, so I knew I had to use collidelist to make collision detection easier on myself.
* Q: What caused the crash when an invader was shot?  
A: Deleting an object from a list while the list is being searched through with a for loop causes an index error.