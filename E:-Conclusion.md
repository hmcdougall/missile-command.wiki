This project was an interesting way to extend our knowledge on FPGAs. We learned how to manage the state transitions of large systems and were introduced to the complexities of considering many elements all controlled by the same clock. This necessitated the need to optimize the amount of state transitions and number of states that could loop to prevent noticeable delays between runtime and output to the screen. 
The most complicated part of this project was attempting to implement hit detection and having the missile trails despawn after destruction. 
This required a significant number of states and variable to be check, and being driven by a single clock complicated the matter. The single clock limited the number of state the machine could have in a single "run" of the FSM before the delay became apparent to the user and caused issues in other parts of the system. 

***

### Citations:
* The VGA modules came from Claire Hopfensperger who got them from Sonny Grooms who originally got them from Obed Amaning-Yeboah
* The PS2 module came from http://www.eecg.toronto.edu/~jayar/ece241_08F/AudioVideoCores/ps2/ps2.html
