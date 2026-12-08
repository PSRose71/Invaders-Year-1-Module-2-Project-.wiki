In this update, I increased the difficulty of the game by making the invaders gradually increase their speed. I also introduced a high-score system, added four barriers and resolved several bugs identified during testing.
Increasing the speed of the invaders
One of the requirements of the assignment was for the invaders to increase their speed as their numbers decreased.

I achieved this by creating a counter with a starting value of two. Each time an invader is destroyed, the counter decreases by one. When it reaches zero, the speed of the fleet increases by one pixel per second and the counter resets to two.

The increase in speed is maintained when a new wave begins.

I chose these values because the starting speed of the fleet is 70 pixels per second and there are 35 invaders in each wave. After four complete waves, the player will have destroyed 140 invaders.

Increasing the speed by one for every two invaders destroyed results in a total increase of 70 pixels per second. This means that the fleet will have doubled its original speed by the start of the fifth wave.

[INSERT CODE SNIPPETS – Lines 175–177 showing the starting values, followed by lines 243–247 showing how the speed increases.]
Creating a high-score system
I wanted the player to be able to keep track of their highest score, even after closing the game.

To achieve this, I used a text file called highscore.txt. When the game starts, it reads the value stored in the file and assigns it to the highscore variable. If the file does not exist, the game creates one with an initial value of zero.

[INSERT CODE SNIPPET – Lines 92–99.]

At the end of the game, the player's final score is compared with the existing high score. If the player's score is higher, the contents of the text file are overwritten with the new score.

I chose to display the previous high score before updating it so that the player can see how much they have beaten their previous record by.

[INSERT CODE SNIPPET – Lines 338–345.]
Creating the barriers
I added four barriers between the player and the invaders. I adapted the calculation I had previously used to centre the invader fleet to position the barriers evenly across the screen.

[INSERT CODE SNIPPET – Lines 140–154, using the earlier version of createBarriers() if available.]

Each barrier starts with ten health points. When a barrier is hit by either the player or an invader, its health decreases by one. Once its health reaches zero, the barrier is removed from the game.

In my original implementation, I used a separate list to keep track of the health of each barrier. The position of each health value in the list corresponded to the position of the barrier in the barrier list.

This was one of the areas I subsequently changed when converting the game to object-oriented programming.

[INSERT CODE SNIPPET – Use the earlier version showing barriers and barrierHealths. These were lines 147–148 and 216–221 in the screenshots from 5 December. This will provide a useful comparison with Update 5.]
Investigating a crash during the ninth wave
During testing, I discovered a bug that caused the game to crash when the first invader of the ninth wave was destroyed.

I initially recorded this as occurring during the fifth wave, but it was actually the ninth wave.

The problem was related to the list containing the point thresholds for gaining extra lives. Each time the player reached a threshold, I removed it from the list.

By the end of the eighth wave, the player had earned enough points to reach all three thresholds, leaving the list empty. When the next invader was destroyed, the game attempted to access the first item in the empty list, resulting in an IndexError.

My initial workaround was to add a very large number to the end of the list so that it was unlikely to become empty.

I later improved this solution by checking whether the list contained any items before attempting to access the first one. This removed the need for an additional threshold.

[INSERT CODE SNIPPETS – Show the original workaround and the final solution.]
- Original workaround: Line 126 in the earlier 326-line version, showing the additional large number.
- Final solution: Lines 12–18 in the latest version, particularly the check on line 14.
- Final list: Line 167 in the latest version.
This bug demonstrated the importance of testing the game beyond the initial waves. The extra-life system appeared to work correctly until all the available thresholds had been reached.
Next stage of development
Although most of the gameplay is now in place, I have decided to restructure the game using object-oriented programming.

Most of my previous programming experience has been in GameMaker, and I have had limited experience of using classes and methods in Python. I wanted to use this project as an opportunity to develop my understanding of these concepts and improve the organisation of my code.

I have added this task to my Kanban board.
<img width="1136" height="718" alt="image" src="https://github.com/user-attachments/assets/7cb22549-09c2-4cc7-aa58-3bf7278831f3" />
