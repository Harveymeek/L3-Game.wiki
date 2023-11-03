Welcome to the L3-Game wiki!

What is the game: 'Samurai Fighter', is a two player fighting game in which players must attack each other with swords to lower the other players HP. Both players can run around and jump to avoid or chase each other. When a player depletes the other players HP to 0 they get a point and the next round starts. There can be up to 3 rounds. The Aim of the game is to gain 2 points before the other player, doing so will make you the winner.


Controls:

Player 1:
a key - move left
d key - move right
w key - jump
space key - attack

Player 2:
left arrow key - move left
right arrow key - move right
up arrow key - jump
space key - attack


Variables and constants:

player1Xsource, player1Ysource, player1Wsource, player1Hsource, player1Xpos, player1Ypos, player1Xspeed, player1Yspeed, PLAYER1_WIDTH, PLAYER1_HEIGHT

player2Xsource, player2Ysource, player2Wsource, player2Hsource, player2Xpos, player2Ypos, player2Xspeed, player2Yspeed, PLAYER2_WIDTH, PLAYER2_HEIGHT

attack1Xpos, attack1Ypos, ATTACK1_WIDTH, ATTACK1_HEIGHT

attack2Xpos, attack2Ypos, ATTACK2_WIDTH, ATTACK2_HEIGHT

health1Xpos, health1Ypos, HEALTH1_WIDTH, HEALTH1_HEIGHT

healthloss1Xpos, healthloss1Ypos, HEALTHLOSS1_WIDTH, HEALTHLOSS1_HEIGHT

health2Xpos, health2Ypos, HEALTH2_WIDTH, HEALTH2_HEIGHT

healthloss2Xpos, healthloss2Ypos, HEALTHLOSS2_WIDTH, HEALTHLOSS2_HEIGHT

centerboxXpos, centerboxYpos, CENTERBOX_WIDTH, CENTERBOX_HEIGHT

D_KEY, A_KEY, W_KEY, SPACE_KEY

RIGHT_KEY, LEFT_KEY, UP_KEY, DOWN_KEY

dKeyPressed, aKeyPressed, wKeyPressed, spaceKeyPressed

rightKeyPressed, leftKeyPressed, upKeyPressed, downKeyPressed

background
        
winbox
        
point1icon
        
point2icon
      
attack1
    
attack2
       
round

point1
point2

winner
gameRun

framesElapsed
framesHold


Functions:

Functions:

Mainloop // runs 60times per second basic runs game

//if gameRun == true then run all functions inside it

// if gameRun is false then display final score and player who won

playerMove

// if keypressed == true (eg left_key)

Then change playerXpos by playerXspeed

// same applies for vertrical movement by playerYpos and player Yspeed changes needed

spriteAnimate

colorText

// draws text gets msg,x,y,f,c,

drawImg

// draws imgs on canvas gets src,x,y,w,h

colorRect

// draws rectangles gets x,y,w,h,c,


Describing 2 relevant implications:

Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity.

aesthetics = ensuring that the program looks appealing and is user friendly by design

explaining 2 relevant implications

Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.

Addressing 2 relevant implications

Functionality = I provided and written instructions alongside the gameCanvas so users know the keys and the goal of the game. I also testing every stage of the game to ensure all bugs were fixed by the time the game was completed.

discussing how the information from planning, testing and trialling of components assisted in the development of a high-quality outcome.

When building the program the initial planning helped set the larger targets / needs of the program. When using the projects area of GitHub where I created the tickets for the main steps of the development of the program it was very helpful for the efficiency that the game was made. I was constantly evaluating what are the next steps that help me stay on track and productive as it stopped me trying to take on a big problem all at once but do smaller steps and this helped me pick up problems and solve them while they were easier to manage.