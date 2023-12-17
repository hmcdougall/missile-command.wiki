# A Brief Description of Missile Command
 
Missile Command is a 1980 game created by Atari. In the original game, a player has six cities to defend from enemy missile attacks that increase in intensity as the game progresses. The player can launch missiles from their base to intercept the enemy missiles. The game concludes when all cities are destroyed by enemy missiles.

In our game, we implemented enemy missiles that fired randomly at the player cities and base. The player could fire back at the enemy missiles in defense. The game should end when both player cities were hit by enemy missiles or the player missile base was hit. 

# Game Logic and Run States

The game was implemented with a large finite state machine, consisting of about 225 potential states. Each state corresponded to different actions or conditions to check, such as updating graphics, firing player missiles, generating random enemy missiles, or detecting if cities had been hit by a missile. 

The game began with generating the background graphics and initializing all the missile graphics to their origins. The game runner portion of the finite state machine would increment any active missiles, generate new enemy missiles, fire any requested player missiles, and check the if the game was over. These steps would continue to loop until the game was over. The screen would then fill with the set game over color to prompt the player.

# VGA

A VGA module was used to display graphics for our game to an external monitor. The VGA module code was supplied by Claire Hopfensperger, who procured the module from Sonny Grooms who initially got it from Obed Amaning-Yeboah. The module was instantiated in the top level game module and allowed us to supply the color and specific x and y coordinates that should be displayed.