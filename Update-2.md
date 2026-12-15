In this update, I created the invader fleet and programmed the invaders to move across the screen. I also added the ability for the player to fire bullets using the space bar, destroy invaders and gain points. The player's score is displayed in the top-left corner of the screen.

I used the movement prototype provided in READ: 11.4 as a starting point for my code. I decided to store the invaders in a list, which proved particularly useful when implementing collision detection later in development.

I created a function that generates the invader fleet based on the number of rows and columns specified. This allows me to change the size of the fleet without having to manually reposition each invader. I also used a calculation to ensure that the fleet is centred horizontally on the screen.

One limitation of this system is that the number of rows cannot exceed the number of entries in invaderTypes, as each row needs to be assigned an invader type. If there are insufficient entries, the game crashes.

<img width="771" height="306" alt="image" src="https://github.com/user-attachments/assets/ccb7967f-ef81-4cbd-8268-179b382a3a1b" />

To ensure that the invaders move together, I used a loop that updates the position of each invader during every frame. As the same movement is applied to each invader, they remain in formation as they move across the screen.

<img width="576" height="480" alt="image" src="https://github.com/user-attachments/assets/c4e01e25-32da-4052-9d88-c4018a10d7c9" />

I chose to use Pygame's collidelist() function for collision detection because the invaders were already stored in a list of Rect objects. This simplified the process of checking whether the player's bullet had collided with an invader.

During testing, I encountered a problem where the game would crash when an invader was destroyed. This was caused by removing an item from a list while iterating through it using a for loop. Removing an item changed the length of the list and the positions of the remaining items, resulting in an IndexError.

Although I managed to resolve this particular issue, I discovered another problem. The player could destroy every invader except the one in the top-left corner of the fleet. I will need to investigate why this particular invader is unaffected.

The Kanban board below shows my progress at this stage. I have completed seven tasks and am currently testing the player's bullets and collision detection.

<img width="1135" height="407" alt="image" src="https://github.com/user-attachments/assets/80501a50-22b8-40d3-bbdf-f4a4a5ebff3f" />
