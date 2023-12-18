# Finite State Machine Over View:

A finite state machine (FSM) was used to control the steps required to build Missile Control. In a simplified form, the FSM implemented the following steps: 
1. Draw background (background fill, ground fill, two player cities, one player missile base)
2. Initialize missile variables
3. While game over conditions were not met, loop through game running steps:
    1. Move forward any active enemy or player missiles
    2. Check if any any enemy missiles hit cities or base or player missile has hit an enemy missile
    3. Move player cursor
    4. Fire player missile
    5. Spawn new enemy missile
    6. Clock delay (this modulates the speed of the missiles)
    7. Check game over conditions
4. Display game over screen

# State Descriptions Simplified:


# Player Input Implementations:
The project has 2 partial implementations and 1 that was ultimately implemented

## PS2 Keyboard
The attempt at implementing was cut due to time. The modules to connect to a PS2 keyboard are instantiated in the code but are unused. The base code for the modules came from: 
http://www.eecg.toronto.edu/~jayar/ece241_08F/AudioVideoCores/ps2/ps2.html   
The controls for the game were mapped out on the keyboard, but due to time restrictions were never fully implemented.

## Button Controls 
The ability for player to select targets and use a switch to fire is partially functional. There were issues debugging the delay between inputs, as a result the 3rd option was implemented. 
![IMG_20231215_171042284](https://github.com/hmcdougall/missile-command/assets/153228473/f8fbc6b0-35ba-4f18-a28c-32f401495606)
                                           (control scheme for button targeting)

## Switch Targeting 
The finalized code has switches to allow the player to select target. The switches are active low to allow for better visualization of which are active and inactive. The switches allowed for the additional feature of multi-fire. The player is able to fire at multiple targets at once.    
![IMG_20231215_170834910](https://github.com/hmcdougall/missile-command/assets/153228473/14f54641-927b-4769-ae0f-99579485d035)
                                  (The gird is laid out in a 4 by 3 x/y plane with 1 being top left and 12 being bottom right)

