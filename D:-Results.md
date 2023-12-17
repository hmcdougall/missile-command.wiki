## Demo Videos

* Missile Command Enemy Missile Spawning:
https://youtu.be/PB5IGaAedX4
  * In this video, you can see enemy missiles randomly span along the top of the screen and progress towards a targeted city or base. The decision on where to spawn (four potential points at the top of the screen) and what to target (two player cities and one player base) is made by shift register modules that send their results to the top level game module. The speed of the enemy missiles is set by a clock delay built into the finite state machine that runs the game. A missile will stop progressing once it reaches the target. The missile should then disappear, which at one point was a working feature in the project. Unfortunately, the functionality was removed when adding the player missiles since it interfered with the progression of the player missiles.

Missile Command Player Multi-Fire Test:
https://youtube.com/shorts/_QgEsYwy2l0

Missile Command Player Single Fire Test:
https://youtube.com/shorts/R4kumhor8gU

Missile Command Targeting Test:
https://youtube.com/shorts/M0rIpVzdv7c


Missile Command Experimental Button Targeting:
https://youtu.be/ggCPtkIgm74