the game will be a little like space invaders or galaga, you will move side to side shooting down falling barrels that will hurt you if they fall on you. if you get hit 5 times you will die and an end game screen will appear. you get points for shooting down barrels. 

barrel - will move down the canvas and change xpos when rest then continue moving down. will break or reset when touching bullet or player.
player - player runs under falling barrels and shots them to get score. can only shoot one bullet at a time.

space bar to shoot .
arrow keys to move - up down left right.
shoot upwards only - pew pew - space bar.
can move side to side.

Planning: 
List of variables you will need (copy paste from your code but simplify = no numbers written in) 

Variables  

            var shooterXpos
            var shooterYpos
            var shooterXspeed
            var shooterYspeed
            const SHOOTER_SIZE

            const LEFT_KEY 
            const RIGHT_KEY 
            const SPACE_KEY 


            var bugXpos
            var bugYpos
            var bugXspeed
            var bugYspeed 
            const BUG_SIZE

            var bulletXpos
            var bulletYpos
            var bulletYspeed
            var bulletSize

            const bullet = new Image();
            const bug = new Image();
            const shooter = new Image();
            const bg = new Image();

            var shooterStartingPos
            var bugStartingPos 

            var spaceKeyPressed 
            var leftKeyPressed 
            var rightKeyPressed 

            var score
            var health
            var gameRun


 

Array  

Enemies (old muliple objects for enemy info) 

 

Object  

enemy 

Enemy variables 

    var bugXpos
            var bugYpos
            var bugXspeed
            var bugYspeed 
            const BUG_SIZE
 

Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 

makeEnemy 

// get all enemy variables 

// create enemy object that holds variables 

// push enemy object into enemies array 

  

drawEnemies 

//forEach loop through enemies array and draw using colorRect function 

 

moveEnemies  

//forEach loop through enemies array moving changing x and y pos 

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 

 

 

colorRect 

// draws rectangle gets x,y,w,h, color  

 relivant implications
copyright- i have copyrighted material

 