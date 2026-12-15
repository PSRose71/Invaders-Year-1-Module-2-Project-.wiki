In this update, I increased the difficulty of the game by making the invaders gradually increase their speed. I also introduced a high-score system, added four barriers and resolved several bugs identified during testing.

One of the requirements of the assignment was for the invaders to increase their speed as their numbers decreased. I achieved this by creating a counter with a starting value of two. Each time an invader is destroyed, the counter decreases by one. When it reaches zero, the speed of the fleet increases by one pixel per second and the counter resets to two. The increase in speed is maintained when a new wave begins.

I chose these values because the starting speed of the fleet is 70 pixels per second and there are 35 invaders in each wave. After four complete waves, the player will have destroyed 140 invaders. Increasing the speed by one for every two invaders destroyed results in a total increase of 70 pixels per second. This means that the fleet will have doubled its original speed by the start of the fifth wave.

<img width="241" height="76" alt="image" src="https://github.com/user-attachments/assets/447d9daa-cd99-42ac-a5a5-239cbfd7772e" />

I wanted the player to be able to keep track of their highest score, even after closing the game. To achieve this, I used a text file called highscore.txt. When the game starts, it reads the value stored in the file and assigns it to the highscore variable. If the file does not exist, the game creates one with an initial value of zero.

<img width="493" height="160" alt="image" src="https://github.com/user-attachments/assets/7b0826ee-e8fd-4f58-b866-d00888581fa5" />

At the end of the game, the player's final score is compared with the existing high score. If the player's score is higher, the contents of the text file are overwritten with the new score. I chose to display the previous high score before updating it so that the player can see how much they have beaten their previous record by.

<img width="1108" height="116" alt="image" src="https://github.com/user-attachments/assets/2fe82fda-e878-4bfa-8261-6e89a0127cdd" />

I added four barriers between the player and the invaders. I adapted the calculation I had previously used to centre the invader fleet to position the barriers evenly across the screen. Each barrier starts with ten health points. When a barrier is hit by either the player or an invader, its health decreases by one. Once its health reaches zero, the barrier is removed from the game.

<img width="679" height="285" alt="image" src="https://github.com/user-attachments/assets/99ee3893-3715-417e-a7ce-375acfc5f811" />

During testing, I discovered a bug that caused the game to crash when the first invader of the ninth wave was destroyed. The problem was related to the list containing the point thresholds for gaining extra lives. Each time the player reached a threshold, I removed it from the list. By the end of the eighth wave, the player had earned enough points to reach all three thresholds, leaving the list empty. When the next invader was destroyed, the game attempted to access the first item in the empty list, resulting in an IndexError. As such, I added a very large number to the end of the list so that it was near-impossible to become empty before the invaders' speed boosts overwhelmed the player. This bug demonstrated the importance of testing the game beyond the initial waves. The extra-life system appeared to work correctly until all the available thresholds had been reached.

Although most of the gameplay is now in place, I have decided to restructure the game using object-oriented programming. Most of my previous programming experience has been in GameMaker, and I have had limited experience of using classes and methods in Python. I wanted to use this project as an opportunity to develop my understanding of these concepts and improve the organisation of my code. As such, I have added this task to my Kanban board.
<img width="1136" height="718" alt="image" src="https://github.com/user-attachments/assets/7cb22549-09c2-4cc7-aa58-3bf7278831f3" />
