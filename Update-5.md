In this update, I began converting the game to use object-oriented programming (OOP), starting with the invaders, invader bullets and barriers.

Most of my previous experience of programming games has been in GameMaker, where I have generally written separate scripts and called them through instances. Defining my own classes and methods in Python was therefore a new experience for me.

I wanted to develop my understanding of OOP and explore how it could improve the structure of my code.
Creating classes
I began by identifying the different objects in my game and considering what information each object needed to store.

For example, each invader needs to store information about its position and type. By creating an Invader class, I was able to store this information within each individual invader object.

[INSERT CODE SNIPPET – Lines 36–40 showing the Invader class and lines 111–115 showing how the individual objects are created.]

Previously, I had used a separate list to track the positions of each row of invaders to determine which type of invader the player had destroyed. Once I had converted the invaders into objects, I could access this information directly from the individual invader.

This allowed me to remove the code that tracked the position of each row, simplifying the process of calculating the player's score.

Before: hitType = invaderTypes[rowPositions.index(hitInvader.y)]
After: hitType = hitInvader.type

The most challenging part of converting the game to OOP was adapting the sections of code that used collidelist().

Previously, my list of invaders consisted of Rect objects. After restructuring the code, the list contained Invader objects, each of which stored a Rect as its hitbox attribute.

I needed to establish how to access these hitboxes so that I could continue using collidelist().

I resolved this by using list comprehension to create a temporary list containing the hitboxes of each invader.

[INSERT CODE SNIPPET – Lines 226–229.]

As the hitboxes appear in the same order as the invaders in the original list, I can use the index returned by collidelist() to identify the invader that has been hit.

I was also able to apply the same approach to collision detection involving the barriers.

[INSERT CODE SNIPPET – Lines 259–264.]
Restructuring the barriers
Another benefit of converting the game to OOP was that I could store each barrier's health within the barrier object itself.

Previously, I had needed to maintain two separate lists, one containing the barriers and another containing their health values. Whenever a barrier was destroyed, I needed to remove the corresponding item from both lists.

Storing the health within the barrier object removed the need for the separate health list and reduced the risk of the two lists becoming inconsistent.

[INSERT CODE SNIPPET – Lines 68–71 showing the attributes of the Barrier class. Save the takeDamage() method below it for Update 6.]
Testing the restructured code
I converted the different sections of the game in stages, testing the game after each change.

Most of the problems I encountered were caused by references to the original variables that I had overlooked when converting the code. Testing each section separately helped me identify which changes had introduced these problems.

The aim of restructuring the code was to maintain the existing gameplay while making the programme easier to understand, modify and develop further.

[DAVEY – Add one specific example of a bug you encountered during the conversion, how you identified it and how you resolved it.]

My remaining priorities are to complete the conversion to OOP, introduce the bonus invader and carry out further testing before submission.



