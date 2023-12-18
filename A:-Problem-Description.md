# Missile Command
The project aimed to build a simplified Missile Command in Verilog HDL using Quartus to be implemented on a FPGA. 

# Design Process


## Elements to be implemented

* VGA output from the FPGA
* Background, Cities, and Base Graphics
* Enemy Missile Graphics and Spawning
* Player Missile Graphics, and Player Input
* Hit Detection and Game-over

## Development Steps 

1. Basic VGA Output & Initial Graphics:
   * The VGA was implemented using a module sourced from Claire Hopsfenburger. The main steps taken to use the FPGA included including the VGA module files in the project, instantiating the VGA adapter module in the top level module, supplying necessary input and output variables to the adapter module, and setting appropriate pin assignments to the FPGA.
   * Once the VGA module was configured correctly, the graphics needed to be understood in order to implement the different components. First, the background was created. Then, the VGA needed to be able to update the path of missiles over time.
2. Game Finite State Machine:
   * The entire game was run using a large finite state machine (about 225 states). The finite state machine needed to initialize all necessary graphics and variables then loop through all steps taken while the game runs. The game running section of the finite state machine should increment the missiles according to a given speed, fire enemy or player missiles as prompted, check if missiles have hit anything, and check if the game is over.  Once the game is over, a game over screen will be displayed.
3. Enemy Missile Spawning:
   *The enemy missile are 
 
4. Player Input:
5. Hit Detection:
   * As part of the finite state machine, the game should be able to identify when player missile intercept enemy missiles and when enemy missiles hit a player's cities or base. Hit detection is made more complicated by the fact that the path of each missile is slightly different and largely determined by the constraint of the resolution of the VGA and the ability to advance single pixels. This problem was addressed by considering a hit based on a range of pixel values (i.e. ±7 pixels in the x and y direction, forming a box)