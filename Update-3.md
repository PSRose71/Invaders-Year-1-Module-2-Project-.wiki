In this update, I resolved the collision detection problem from my previous update. I also programmed the invaders to fire at the player, introduced a lives system and added the ability for a new wave of invaders to appear once the previous wave has been destroyed.

The problem with the top-left invader was caused by my misunderstanding of how Pygame's collidelist() function works.

I had originally assumed that the function returned 0 when no collision was detected. However, it actually returns -1 when there is no collision and returns the index of the object in the list when a collision occurs.

As Python lists start at index 0, the invader in the top-left corner returned a value of 0 when hit. My original code interpreted this as no collision having occurred, which explained why this was the only invader that could not be destroyed.

I corrected this by checking whether the returned index was different from -1. This also allowed me to use the returned index to identify which invader had been hit.

[INSERT CODE SNIPPET – Lines 227–229 and 241 from the latest version, or preferably the corrected collision detection code from Update 3. Showing the original and corrected code together would be particularly effective.]
Programming the invaders to fire
To make the game less predictable, I programmed the invaders to fire at random intervals.

During each frame, the game generates a random number between 1 and fireRate, which has a default value of 100. If the number generated is 1, the game selects an invader at random.

There are three types of invader in my game. The crab and squid invaders can fire at the player, whereas the octopus invaders cannot.

In the later version of my code, I restricted the random selection to the first 21 remaining invaders in the list, or fewer if fewer than 21 remain. This is because the first 21 invaders at the start of each wave are the crab and squid invaders. This reduces the likelihood of selecting an invader that cannot fire.

[INSERT CODE SNIPPET – Lines 269–273 showing the random selection process. If using the original Update 3 code, check whether the restriction to 21 invaders had been introduced at this point.]
Developing the lives system
The player starts the game with three lives and loses a life each time they are hit by an invader's bullet. I also wanted to give the player the opportunity to gain additional lives as their score increases.

The scoring system was inspired by an arcade-style platform game called Annalynn, in which the player earns an additional life at 2,000, 8,000 and 16,000 points.

Destroying an entire wave of invaders in my game gives the player 700 points. As 700 is 35% of 2,000, I decided to apply the same percentage to each of the extra-life thresholds in Annalynn.

Annalynn     | Calculation     | My game

2,000        | 2,000 × 0.35    | 700
8,000        | 8,000 × 0.35    | 2,800
16,000       | 16,000 × 0.35   | 5,600

This allowed me to adapt an existing game mechanic to suit the scoring system in my own game.

I stored the point thresholds in a list and removed each threshold once the player had reached it. This prevented the player from repeatedly gaining additional lives for reaching the same score.

[INSERT CODE SNIPPET – Line 167 showing the extra-life thresholds and the equivalent of lines 12–18 from the earlier version. Check the discrepancy between 5,400 and 5,600 before including this.]
Creating subsequent waves
Each time an invader is destroyed, the game checks the length of the invader list. If the list is empty, the game calls the createInvaders() function again to generate a new fleet.

Reusing this function meant that I did not need to write separate code to create subsequent waves.

[INSERT CODE SNIPPET – Lines 248–251.]

At this stage, I have completed most of the core gameplay. My remaining tasks include increasing the speed of the invaders, introducing barriers, adding a bonus invader and implementing a high-score system.


<img width="1136" height="584" alt="image" src="https://github.com/user-attachments/assets/9df594f3-f096-46cf-bce6-773e6ca2f72e" />
