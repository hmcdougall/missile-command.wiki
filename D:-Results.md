## Demo Videos

* Missile Command Enemy Missile Spawning:
https://youtu.be/PB5IGaAedX4
  * In this video, you can see enemy missiles randomly span along the top of the screen and progress towards a targeted city or base. The decision on where to spawn (four potential points at the top of the screen) and what to target (two player cities and one player base) is made by shift register modules that send their results to the top level game module. The speed of the enemy missiles is set by a clock delay built into the finite state machine that runs the game. A missile will stop progressing once it reaches the target. The missile should then disappear, which at one point was a working feature in the project. Unfortunately, the functionality was removed when adding the player missiles since it interfered with the progression of the player missiles.

* Missile Command Targeting Test:
https://youtube.com/shorts/M0rIpVzdv7c
    * In this video, you can see all the potential targets for player missiles to fire at. The potential options form a four by three grid and appear as yellow dots on the screen, displayed by the VGA. First, switches are used to turn on the top four target options. Then, they are turned off and the middle row of targets is displayed. Finally, the bottom row is turned on, then off.

* Missile Command Player Multi-Fire Test:
https://youtube.com/shorts/_QgEsYwy2l0
    * In this video, you can see us turn on all the potential targets for player missiles and fire. The targets are turned on by turning on the corresponding switch to low. When the fire switch is turned to high, the game fires towards all selected targets. You can see the missiles increment forward, and it takes longer to reach the targets that are further away. Similar to the enemy missiles, the player missiles should disappear after reaching their target but the functionality was not completed.

* Missile Command Player Single Fire Test:
https://youtube.com/shorts/R4kumhor8gU
    * In this video, different player missiles are fired at different times. Player missiles can be fired one at a time or multiple at a time. The procedure to fire one or multiple missiles is to select the targets using the switches (all targets to be fired at will appear with a yellow dot) and then turn on the fire switch. The fire switch can then be turned off and player targets can be adjusted as necessary to be ready to fire again.

* Missile Command Experimental Button Targeting:
https://youtu.be/ggCPtkIgm74
    * In this video, the experimental button targeting is shown. We were working to implement this feature as a way to select positions for player missiles to target instead of using individual switches for each target. You can see the player is able to select the top right or lift target positions or the bottom left or right target positions. The target is controlled by pressing the four buttons available on the FPGA. The four buttons increase x, decrease x, increase y, and decrease y.