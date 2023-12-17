# Finite State Machine Over View:

A finite state machine (FSM) was used to control the steps required to build Missile Control. In a simplified form, the FSM implemented the following steps: 
1. Draw background (background fill, ground fill, two player cities, one player missile base)
2. Initialize missile variables
3. While game over conditions were not met, loop through game running steps:
    a. Move forward any active enemy or player missiles
    b. Check if any any enemy missiles hit cities or base or player missile has hit an enemy missile
    c. Move player cursor
    d. Fire player missile
    e. Spawn new enemy missile
    f. Clock delay (this modulates the speed of the missiles)
    g. Check game over conditions
4. Display game over screen

# State Descriptions Simplified:

# Player Input Implementations:




