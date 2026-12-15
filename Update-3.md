In this update, I resolved the collision detection problem from my previous update. I also programmed the invaders to fire at the player, introduced a lives system and added the ability for a new wave of invaders to appear once the previous wave has been destroyed.

The problem with the top-left invader was caused by my misunderstanding of how Pygame's collidelist() function works. I had originally assumed that the function returned 0 when no collision was detected. However, it actually returns -1 when there is no collision and returns the index of the object in the list when a collision occurs. As Python lists start at index 0, the invader in the top-left corner returned a value of 0 when hit. My original code interpreted this as no collision having occurred, which explained why this was the only invader that could not be destroyed. I corrected this by checking whether the returned index was different from -1. This also allowed me to use the returned index to identify which invader had been hit.

<img width="456" height="79" alt="image" src="https://github.com/user-attachments/assets/a44245d8-efb4-4626-a9a7-f386775a6f26" />

To make the game less predictable, I programmed the invaders to fire at random intervals. During each frame, the game generates a random number between 1 and fireRate, which has a default value of 100. If the number generated is 1, the game selects an invader at random. Crab and squid invaders can fire at the player, whereas octopus invaders cannot.

<img width="1036" height="325" alt="image" src="https://github.com/user-attachments/assets/52c416cf-04ee-49d0-803c-0bad2198991b" />

The player starts the game with three lives and loses a life each time they are hit by an invader's bullet. I also wanted to give the player the opportunity to gain additional lives as their score increases. I took inspiration from an arcade-style platform game called Annalynn, in which the player earns an additional life at 2,000, 8,000 and 16,000 points.

Destroying an entire wave of invaders in my game gives the player 700 points. As 700 is 35% of 2,000, I decided to apply the same percentage to each of the extra-life thresholds in Annalynn, which allowed me to adapt an existing game mechanic to suit the scoring system in my own game. I stored the point thresholds in a list and removed each threshold once the player had reached it. This prevented the player from repeatedly gaining additional lives for reaching the same score.

<img width="672" height="97" alt="image" src="https://github.com/user-attachments/assets/0053fcd0-589c-469d-8b99-f5fd43a7d29c" />

Each time an invader is destroyed, the game checks the length of the invader list. If the list is empty, the game calls the createInvaders() function again to generate a new fleet. Reusing this function meant that I did not need to write separate code to create subsequent waves.

<img width="469" height="99" alt="image" src="https://github.com/user-attachments/assets/75c48519-d6eb-4a94-9704-c1c60af86fe4" />

At this stage, I have completed most of the core gameplay. My remaining tasks include increasing the speed of the invaders, introducing barriers, adding a bonus invader and implementing a high-score system.

<img width="1136" height="584" alt="image" src="https://github.com/user-attachments/assets/9df594f3-f096-46cf-bce6-773e6ca2f72e" />
